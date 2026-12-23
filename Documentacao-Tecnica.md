# Documentação técnica

## Arquitetura

```text
outbox do core -> transporte do plugin -> SES (SendEmail, HTTPS)
```

O core cuida da fila, do layout e das tentativas; o plugin registra o transporte com `ctx.core.email.registerTransport`, liberado pelo acesso `email:transport`. Um transporte ativo por vez. Contrato em [docs/plugins.md](https://github.com/plantao365/app/blob/main/docs/plugins.md).

## Estrutura do repositório

| Caminho | Papel |
| --- | --- |
| `plantao365.plugin.json` | manifesto: acesso pedido e configurações |
| `server/index.ts` | registra o transporte e cria o cliente SES |
| `server/transport.ts` | converte a mensagem do core em `SendEmail` |
| `server/require-shim.ts` | permite carregar o AWS SDK no bundle ESM; primeiro import |
| `vendor/` | `plugin-sdk` empacotado |

O plugin não tem banco, API própria, telas, eventos nem jobs.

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
    }
  ]
}
```

A saída HTTPS (443) para o SES precisa estar liberada.

## Build e versionamento

```sh
npm ci
npm run typecheck
npm test
npm run build   # gera o .p365
```

Release automático por semantic-release; ver [CONTRIBUTING](https://github.com/plantao365/aws-ses-plugin/blob/main/CONTRIBUTING.md).

## Testes

`server/index.test.ts` simula o cliente SES: remetente, logo inline, configuration set, falta de remetente e falta de autorização.

## Solução de problemas

| Sintoma | Causa provável |
| --- | --- |
| Plugin `failed` com "Autorize o acesso" | instalado sem autorizar `email:transport` |
| "Transporte de e-mail do plugin indisponível" no log | plugin habilitado, mas não carregou |
| "Remetente não configurado" | sem remetente no plugin e sem `SMTP_FROM` |
| `AccessDenied` no envio | role sem `ses:SendEmail` ou condição de remetente diferente |
| `MessageRejected: Email address is not verified` | conta em sandbox ou identidade não verificada |
