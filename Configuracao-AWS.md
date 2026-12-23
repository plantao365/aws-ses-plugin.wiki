# Configuração AWS: role e credenciais

O plugin roda **dentro do processo da API** do Plantão365 e não tem campo para chave ou senha. Ele usa a cadeia padrão de credenciais do AWS SDK. Por isso a permissão precisa estar no ambiente **da API** (no `docker-compose.yml` padrão, o serviço `api`; na imagem única, `app`; no Kubernetes, o deployment `plantao365-api`). O container `web` não precisa de nada.

Os exemplos usam os nomes `plantao365-ses`, `123456789012`, `us-east-1` e `noreply@exemplo.com`: troque pelos seus. O envio pelo SES real com a **task role no ECS** foi confirmado em 23/12/2026; os comandos abaixo e os demais cenários seguem o funcionamento padrão da AWS e não foram testados com este plugin.

| Onde a API roda | Como entregar a credencial |
| --- | --- |
| [ECS (Fargate ou EC2)](#ecs-task-role) | **task role** |
| [EC2 com Docker](#ec2-com-docker) | role da instância (instance profile) |
| [EKS](#eks) | Pod Identity ou IRSA |
| [Fora da AWS](#fora-da-aws) | variáveis `AWS_*` |

## Política de envio

Igual em todos os casos. Salve como `ses-envio.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": ["ses:SendEmail", "ses:SendRawEmail"],
      "Resource": "*",
      "Condition": { "StringEquals": { "ses:FromAddress": "noreply@exemplo.com" } }
    },
    { "Effect": "Allow", "Action": "ses:GetAccount", "Resource": "*" }
  ]
}
```

O endereço em `ses:FromAddress` precisa ser o mesmo remetente usado pelo plugin. `ses:GetAccount` serve só ao botão **Testar conexão**.

## ECS: task role

O ECS tem duas roles, e a política vai na **task role**:

| Campo da task definition | Quem usa | Recebe a política do SES? |
| --- | --- | :-: |
| `taskRoleArn` | a aplicação dentro do container | **sim** |
| `executionRoleArn` | o agente do ECS, para baixar a imagem, ler secrets e gravar logs | não |

### 1. Criar a role

`ecs-trust.json`, que permite às tasks assumir a role:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": { "Service": "ecs-tasks.amazonaws.com" },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

```sh
aws iam create-role --role-name plantao365-ses --assume-role-policy-document file://ecs-trust.json
aws iam put-role-policy --role-name plantao365-ses --policy-name ses-envio --policy-document file://ses-envio.json
```

Se a task **já tem** uma task role, não crie outra: rode só o `put-role-policy` nela.

### 2. Associar à task

Na task definition da API, no nível da task (fora de `containerDefinitions`):

```json
{
  "family": "plantao365-api",
  "taskRoleArn": "arn:aws:iam::123456789012:role/plantao365-ses",
  "executionRoleArn": "arn:aws:iam::123456789012:role/ecsTaskExecutionRole",
  "containerDefinitions": [
    {
      "name": "api",
      "environment": [{ "name": "AWS_REGION", "value": "us-east-1" }]
    }
  ]
}
```

O trecho mostra só o que interessa aqui. Pelo console: **ECS › Task definitions › Create new revision › Task role**.

Quem cria ou atualiza a task definition precisa de `iam:PassRole` sobre a role.

### 3. Aplicar no service

Registre a nova revisão e atualize o service. Só tasks novas recebem a role.

```sh
aws ecs register-task-definition --cli-input-json file://task-definition.json
aws ecs update-service --cluster MEU-CLUSTER --service plantao365-api --task-definition plantao365-api --force-new-deployment
```

### Em Terraform

```hcl
resource "aws_iam_role" "plantao365_ses" {
  name = "plantao365-ses"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect    = "Allow"
      Principal = { Service = "ecs-tasks.amazonaws.com" }
      Action    = "sts:AssumeRole"
    }]
  })
}

resource "aws_iam_role_policy" "ses_envio" {
  name   = "ses-envio"
  role   = aws_iam_role.plantao365_ses.id
  policy = file("ses-envio.json")
}

resource "aws_ecs_task_definition" "api" {
  # ... demais argumentos
  task_role_arn = aws_iam_role.plantao365_ses.arn
}
```

## EC2 com Docker

1. Crie a role com o mesmo procedimento acima, trocando o principal por `ec2.amazonaws.com`.
2. Associe à instância em **EC2 › Actions › Security › Modify IAM role**.
3. O container precisa alcançar o serviço de metadados. Com IMDSv2, aumente o limite de saltos para 2:

```sh
aws ec2 modify-instance-metadata-options --instance-id i-0123456789abcdef0 --http-put-response-hop-limit 2 --http-tokens required
```

Todos os containers da instância passam a poder usar essa role.

4. Informe a região (ver [Docker Compose](#variáveis-no-docker-compose)) ou escolha-a na tela do plugin.

## EKS

O manifesto do app não define `serviceAccountName`. Crie um ServiceAccount no namespace `plantao365` e use-o no deployment:

```sh
kubectl -n plantao365 create serviceaccount plantao365-api
kubectl -n plantao365 patch deployment plantao365-api -p '{"spec":{"template":{"spec":{"serviceAccountName":"plantao365-api"}}}}'
```

Depois ligue o ServiceAccount à role por um dos dois caminhos:

- **Pod Identity** (com o add-on EKS Pod Identity Agent): a role confia em `pods.eks.amazonaws.com` (`sts:AssumeRole` e `sts:TagSession`).

  ```sh
  aws eks create-pod-identity-association --cluster-name MEU-CLUSTER --namespace plantao365 --service-account plantao365-api --role-arn arn:aws:iam::123456789012:role/plantao365-ses
  ```

- **IRSA**: a role confia no provedor OIDC do cluster, e o ServiceAccount recebe a anotação `eks.amazonaws.com/role-arn`.

Reinicie os pods (`kubectl -n plantao365 rollout restart deployment plantao365-api`). Se você aplica os manifestos com Kustomize, leve o ServiceAccount e o `serviceAccountName` para eles, para o próximo `apply` não desfazer o ajuste.

## Fora da AWS

Crie um usuário IAM só para isso, com a política de envio, e informe `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` e `AWS_REGION` ao processo da API. Guarde a chave como segredo e nunca a versione.

### Variáveis no Docker Compose

Os arquivos `docker-compose.yml` do app listam uma a uma as variáveis do container, e **as `AWS_*` não estão na lista**: colocá-las só no `.env` não tem efeito. Crie um `docker-compose.override.yml`:

```yaml
services:
  api: # na imagem única, use "app"
    environment:
      AWS_REGION: ${AWS_REGION}
      AWS_ACCESS_KEY_ID: ${AWS_ACCESS_KEY_ID}
      AWS_SECRET_ACCESS_KEY: ${AWS_SECRET_ACCESS_KEY}
```

Em EC2 com role da instância, deixe só a linha `AWS_REGION`. Na imagem única, inclua o arquivo no comando: `docker compose -f docker-compose.single.yml -f docker-compose.override.yml up -d`.

## Conferir

1. Em **Integrações › E-mail › Configuração**, escolha a região, informe o remetente e salve.
2. Clique em **Testar conexão**: confirma credencial, região e `ses:GetAccount`.
3. Use **Enviar e-mail de teste**: confirma a permissão de envio e a identidade verificada.

| Erro | Causa provável |
| --- | --- |
| erro de credenciais (`Could not load credentials`) | task sem `taskRoleArn`, task antiga ainda no ar, limite de saltos do IMDS ou variáveis que não chegaram ao container |
| `AccessDenied` | política na execution role em vez da task role, ou remetente diferente de `ses:FromAddress` |
| `Region is missing` | sem `AWS_REGION` e sem região escolhida no plugin |
