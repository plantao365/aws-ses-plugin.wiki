# Documentação funcional

Com o plugin ativo, todos os e-mails do Plantão365 (convites, escala, trocas, lembretes) saem pela API do Amazon SES. Telas, textos e destinatários não mudam.

## Quem pode fazer o quê

Não há permissões próprias. Instalar, habilitar e configurar usam as permissões de plugins do Plantão365.

## 1. Antes de instalar

- Identidade (domínio ou endereço) verificada no SES.
- Permissão de envio para o processo da API (ver [[Documentacao-Tecnica]]).
- Conta SES em sandbox só entrega para destinatários verificados.

## 2. Ativar

1. Baixe o `.p365` do [último release](https://github.com/plantao365/aws-ses-plugin/releases/latest).
2. Em **Configuração › Plugins**, instale de arquivo e autorize **Entregar os e-mails do app**. O plugin passa a ver destinatários e conteúdo de todos os e-mails.
3. Habilite o plugin.

## 3. Configurar

| Campo | Uso |
| --- | --- |
| Remetente | identidade verificada no SES; vazio usa o `SMTP_FROM` |
| Região do SES | ex.: `us-east-1`; vazio usa `AWS_REGION` |
| Configuration set | opcional |

## 4. Se algo falhar

- Falha de envio: o Plantão365 tenta de novo, como no SMTP.
- Plugin habilitado que não carrega: os e-mails ficam pendentes e **não** saem por SMTP.

## 5. Desabilitar ou remover

A entrega volta ao SMTP. Sem SMTP configurado, o app volta a só registrar o e-mail em log, sem enviar.
