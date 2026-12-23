# Documentação técnica

## Arquitetura

```text
outbox do core -> transporte do plugin -> grava em plugin_aws_ses.emails -> SES (SendEmail, HTTPS)
```

O core cuida da fila, do layout e das tentativas; o plugin registra o transporte com `ctx.core.email.registerTransport`, liberado pelo acesso `email:transport`. Um transporte ativo por vez. Contrato em [docs/plugins.md](https://github.com/plantao365/app/blob/main/docs/plugins.md).

## Estrutura do repositório

| Caminho | Papel |
| --- | --- |
| `plantao365.plugin.json` | manifesto: acesso ao core, seção de menu e permissões |
| `server/index.ts` | registra o transporte e expõe a API em `/api/extensions/aws-ses` |
| `server/delivery.ts` | grava, envia e marca o resultado |
| `server/store.ts` | SQL de configuração e envios |
| `migrations/` | tabelas `config` e `emails` |
| `web/` | telas (visão geral, e-mails, detalhe, configuração, envio de teste) |
| `server/transport.ts` | converte a mensagem do core em `SendEmail` |
| `server/require-shim.ts` | permite carregar o AWS SDK no bundle ESM; primeiro import |
| `vendor/` | `plugin-sdk` e `web-sdk` empacotados |

O core não informa um identificador da mensagem: uma nova tentativa é reconhecida pelo conteúdo (destinatário, título e corpo) e reaproveita o registro. Depois de um reenvio manual, a mesma mensagem não sai de novo por 24 horas. O plugin não tem eventos nem jobs.

## Permissões AWS

Credenciais pela cadeia padrão do AWS SDK: task role (ECS), role da instância ou variáveis `AWS_*`.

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

A saída HTTPS (443) para o SES precisa estar liberada.

Para testar sem a AWS, a variável `AWS_ENDPOINT_URL_SESV2` do AWS SDK aponta o plugin para um SES simulado.

## Build e versionamento

```sh
npm ci
npm run typecheck
npm test
npm run build   # gera o .p365
```

Release automático por semantic-release; ver [CONTRIBUTING](https://github.com/plantao365/aws-ses-plugin/blob/main/CONTRIBUTING.md).

## Testes

`server/index.test.ts` cobre a entrega (grava antes de enviar, falhas, reenvio) e a validação da configuração; `web/web.test.tsx` cobre a lista de e-mails. O SQL não tem teste automatizado.

## Solução de problemas

| Sintoma | Causa provável |
| --- | --- |
| Plugin `failed` com "Autorize o acesso" | instalado sem autorizar `email:transport` |
| "Transporte de e-mail do plugin indisponível" no log | plugin habilitado, mas não carregou |
| "Remetente não configurado" | sem remetente no plugin e sem `SMTP_FROM` |
| `AccessDenied` no envio | role sem `ses:SendEmail` ou condição de remetente diferente |
| `MessageRejected: Email address is not verified` | conta em sandbox ou identidade não verificada |
