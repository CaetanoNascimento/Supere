# Esteira genérica no Azure DevOps (Docker → ECR → EC2 com HTTPS)

Um único `azure-pipelines.yml`, **igual para todos os apps**. Para publicar um app novo você
copia o arquivo para o repositório do app e preenche variáveis no Azure. Nada no YAML muda.

```mermaid
flowchart LR
    Push[git push] --> AZ[Azure Pipelines]
    AZ -->|cria o repo se faltar + push| ECR[(Amazon ECR)]
    AZ -->|ssm send-command, sem SSH| EC2
    subgraph EC2[EC2 - tag Name = INSTANCE_NAME]
      Edge[edge-caddy :80/:443<br/>HTTPS Let's Encrypt] --> A1[app-1]
      Edge --> A2[app-2]
      Edge --> A3[...]
    end
    ECR -->|docker pull via IAM role| EC2
    SSM[(SSM Parameter Store<br/>SSM_PATH)] -.->|.env do app| EC2
```

## O que a esteira faz a cada push na `master`/`main`

1. **Valida as variáveis** e para com uma mensagem clara se faltar alguma.
2. **Cria o repositório no ECR** se ele não existir (scan de vulnerabilidades no push, mantém as 20
   imagens mais recentes) e acha a EC2 pela tag `Name`, conferindo se está online no SSM.
3. **Builda e envia** `<repo>:<sha>` e `:latest` (e `:migrate-<sha>` se houver `MIGRATE_TARGET`).
4. **Publica na EC2 via SSM Run Command**:
   - na primeira vez, cria o proxy compartilhado `edge-caddy` (portas 80/443) e a rede `edge`;
   - gera o `.env` do app a partir do SSM Parameter Store (`SSM_PATH`), com permissão 600;
   - roda as migrations, se houver: se falharem, nada muda;
   - sobe o container novo **ao lado** do antigo e testa `HEALTH_PATH` por até 90 s;
   - escreve `/opt/edge/sites/<APP_NAME>.caddy` e recarrega o Caddy: o tráfego muda sem queda;
   - remove o container e a imagem anteriores.

   Se o teste falhar, o container novo é apagado e **a versão anterior continua no ar**.
   Se o domínio já pertencer a outro app, o Caddy recusa e nada muda.

Testado com docker-in-docker: primeiro deploy, troca sob tráfego (0 erros em 168 requisições),
versão quebrada, dois apps na mesma máquina, domínio repetido, porta ocupada, variáveis do SSM
com `&`, `=`, `<>` e espaços, e re-execução do mesmo commit.

## Variáveis (Azure DevOps → Pipelines → seu pipeline → Edit → Variables)

| Variável | Obrigatória | Padrão | Exemplo |
|---|---|---|---|
| `APP_NAME` | sim | | `supereofim` |
| `DOMAINS` | sim | | `supereofim.com.br www.supereofim.com.br` (o 1º é o principal, os outros redirecionam) |
| `APP_PORT` | sim | | `80` (nginx), `3000` (Next/Node) |
| `AWS_ACCESS_KEY_ID` | sim, **secreta** | | |
| `AWS_SECRET_ACCESS_KEY` | sim, **secreta** | | |
| `AWS_REGION` | | `us-east-2` | |
| `ECR_REPOSITORY` | | `APP_NAME` | |
| `INSTANCE_NAME` | | `website_server` | tag `Name` da EC2 |
| `DOCKERFILE` | | `Dockerfile` | `supereofim/dockerfile` |
| `BUILD_CONTEXT` | | `.` | `supereofim` |
| `BUILD_TARGET` | | | `run` (stage final de um Dockerfile multi-stage) |
| `MIGRATE_TARGET` | | | `migrate` (stage que roda as migrations e sai) |
| `SSM_PATH` | | | `/apps/meu-app` |
| `HEALTH_PATH` | | `/` | `/api/health` (precisa responder 2xx/3xx) |
| `MEMORY_LIMIT` | | | `512m` |

Variáveis de ambiente do app (senhas, URLs de banco, chaves de API) ficam no **SSM Parameter
Store**, nunca no Azure nem no repositório:

```bash
aws ssm put-parameter --region us-east-2 --type SecureString \
  --name /apps/meu-app/DATABASE_URL --value "mysql://..."
```

Cada parâmetro vira uma variável com o nome final do caminho (`DATABASE_URL`). Valores precisam
ser de uma linha só (para um certificado, guarde em base64).

## Publicar um app novo

1. No repositório do app: um `Dockerfile` e uma cópia **sem alterações** de `azure-pipelines.yml`.
2. No DNS: registro `A` de cada domínio apontando para o IP da EC2. Na Cloudflare, use SSL/TLS
   **Full (strict)**.
3. No Azure DevOps: *New pipeline* → repositório do app → *Existing Azure Pipelines YAML file* →
   `/azure-pipelines.yml` → *Variables* (tabela acima) → *Run*.

Para voltar a uma versão anterior: no Azure, abra a execução do commit desejado e clique em
*Rerun*, ou rode o pipeline escolhendo esse commit.

## Configuração única na AWS

### Usuário IAM da esteira

Um usuário (ex.: `azure-pipelines-apps`) com access key cadastrada como secreta no Azure e esta
policy. A `SendCommand` só vale para EC2 cuja tag `Name` esteja na lista:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": ["ecr:GetAuthorizationToken", "ec2:DescribeInstances",
        "ssm:DescribeInstanceInformation", "ssm:GetCommandInvocation"], "Resource": "*" },
    { "Effect": "Allow",
      "Action": ["ecr:DescribeRepositories", "ecr:CreateRepository", "ecr:PutLifecyclePolicy",
        "ecr:BatchCheckLayerAvailability", "ecr:InitiateLayerUpload", "ecr:UploadLayerPart",
        "ecr:CompleteLayerUpload", "ecr:PutImage", "ecr:BatchGetImage"],
      "Resource": "arn:aws:ecr:us-east-2:<ACCOUNT_ID>:repository/*" },
    { "Effect": "Allow", "Action": "ssm:SendCommand",
      "Resource": "arn:aws:ec2:us-east-2:<ACCOUNT_ID>:instance/*",
      "Condition": { "StringEquals": { "ssm:resourceTag/Name": ["website_server"] } } },
    { "Effect": "Allow", "Action": "ssm:SendCommand",
      "Resource": "arn:aws:ssm:us-east-2::document/AWS-RunShellScript" }
  ]
}
```

### EC2 de destino

- Amazon Linux 2023 com Docker ativo (o `infra-as-code/user_data.sh` já instala) e SSM Agent online.
- Security Group com 80 e 443 abertos (porta 22 pode ficar fechada).
- Instance profile com `AmazonEC2ContainerRegistryReadOnly`, `AmazonSSMManagedInstanceCore` e,
  se usar `SSM_PATH`, leitura dos parâmetros:

  ```json
  { "Effect": "Allow", "Action": ["ssm:GetParametersByPath"],
    "Resource": "arn:aws:ssm:us-east-2:<ACCOUNT_ID>:parameter/apps/*" }
  ```

- As portas 80/443 precisam estar livres ou já com o `edge-caddy`. Se outro container ocupar essas
  portas, a esteira **para** sem tocar nele e explica o motivo.

> Hoje a `website_server` tem o ClearPrice com o próprio Caddy nas portas 80/443, fora desta
> esteira. Enquanto for assim, o deploy de outro app nessa máquina para no passo do proxy. Opções:
> migrar o ClearPrice para a esteira ou usar outra EC2 (`INSTANCE_NAME`).

## Operação na EC2

```bash
aws ssm start-session --region us-east-2 --target <instance-id>   # shell sem SSH

sudo docker ps --filter label=edge.app                 # apps publicados pela esteira
sudo docker logs -f <container>                        # logs do app
sudo docker logs -f edge-caddy                         # logs do proxy e dos certificados
ls /opt/edge/sites/                                    # um arquivo por app
cat /opt/apps/<APP_NAME>/current-tag                   # versão no ar
```

Remover um app: apague `/opt/edge/sites/<APP_NAME>.caddy`, rode
`sudo docker exec edge-caddy caddy reload --config /etc/caddy/Caddyfile` e remova os containers com
`sudo docker rm -f $(sudo docker ps -aq --filter label=edge.app=<APP_NAME>)`.
