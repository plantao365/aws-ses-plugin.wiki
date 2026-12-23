# Documentação funcional

Com o plugin ativo, todos os e-mails do Plantão365 (convites, escala, trocas, lembretes) saem pela API do Amazon SES. Textos e destinatários não mudam. As telas ficam em **Integrações › E-mail (Amazon SES)**.

## Quem pode fazer o quê

Instalar e habilitar usam as permissões de plugins do Plantão365. As telas têm permissões próprias:

| Permissão | Libera |
| --- | --- |
| Configurar o Amazon SES | configuração, teste de conexão e envio de teste |
| Ver e-mails enviados pelo SES | destinatário, título e situação |
| Ver o conteúdo dos e-mails | corpo da mensagem, que pode ter link de acesso |
| Reenviar e-mails com falha | novo disparo de um e-mail que falhou |

Os e-mails são globais: quem tem a permissão em uma equipe vê os de todas.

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

## 4. Acompanhar os envios

A aba **E-mails** lista o que passou pelo plugin, do mais recente para o mais antigo (até 500), com busca e filtros. Cada mensagem é gravada antes do envio. No detalhe aparecem o erro, a orientação para resolver e o botão de reenvio. E-mails anteriores à ativação não aparecem, e ainda não há expurgo automático.

## 5. Se algo falhar

- Falha de envio: o Plantão365 tenta de novo, como no SMTP.
- Plugin habilitado que não carrega: os e-mails ficam pendentes e **não** saem por SMTP.

## 6. Desabilitar ou remover

A entrega volta ao SMTP. Sem SMTP configurado, o app volta a só registrar o e-mail em log, sem enviar.
