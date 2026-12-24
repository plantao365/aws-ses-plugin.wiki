# Documentação funcional

Com o plugin ativo, todos os e-mails do Plantão365 (convites, escala, trocas, lembretes) saem pela API do Amazon SES. Textos e destinatários não mudam. As telas ficam em **Integrações › E-mail**.

- [Antes de instalar](#1-antes-de-instalar)
- [Instalar e habilitar](#2-instalar-e-habilitar)
- [Permissões](#3-permissões)
- [Configurar](#4-configurar)
- [Enviar um teste](#5-enviar-um-teste)
- [Visão geral](#6-visão-geral)
- [E-mails enviados](#7-e-mails-enviados)
- [Detalhe e reenvio](#8-detalhe-e-reenvio)
- [Se algo falhar](#9-se-algo-falhar)
- [Desabilitar ou remover](#10-desabilitar-ou-remover)

## 1. Antes de instalar

- Plantão365 2.13.0 ou mais novo.
- Identidade (domínio ou endereço) verificada no SES, na região que será usada.
- Credenciais AWS para o processo da API, com permissão de envio (passo a passo em [[Configuracao-AWS]]).
- Conta SES em sandbox só entrega para destinatários verificados.

## 2. Instalar e habilitar

1. Baixe o `.p365` do [último release](https://github.com/plantao365/aws-ses-plugin/releases/latest).
2. Em **Configuração › Plugins**, clique em **Instalar de arquivo**, escolha o pacote e clique em **Revisar**.
3. Marque o acesso **Entregar os e-mails do app**. Com ele, o plugin passa a ver destinatários e conteúdo de todos os e-mails. Para guardar credenciais (chaves de acesso ou Roles Anywhere), marque também **Criptografar segredos** e **Decifrar segredos**.
4. Marque **Habilitar após instalar** e clique em **Instalar**.

![Revisão antes de instalar](images/instalar-revisao.png)

O plugin aparece na lista com a situação **Habilitado**.

![Plugin instalado](images/plugins-instalado.png)

Em **Detalhes** ou **Editar** ficam a situação, o botão de atualizar, o acesso autorizado e a remoção. O plugin não tem campos nesta tela: a configuração é feita em **Integrações › E-mail**.

![Tela do plugin em Configuração](images/plugin-configuracao.png)

Quem já está com o app aberto precisa recarregar a página para ver o menu **Integrações › E-mail**.

## 3. Permissões

| Permissão | Libera |
| --- | --- |
| `aws-ses.config:manage` | aba Configuração, teste de conexão e envio de teste |
| `aws-ses.email:view` | aba E-mails: destinatário, título e situação |
| `aws-ses.email-content:view` | corpo da mensagem, que pode ter link de acesso |
| `aws-ses.email:resend` | reenviar e-mails com falha |

A Visão geral aparece para quem tem `config:manage` ou `email:view`. Instalar e habilitar usam as permissões de plugins do próprio Plantão365.

Declarar não concede acesso: depois de instalar, só o Admin tem as quatro. Atribua aos demais papéis em **Configuração › Papéis** e confira em **Configuração › Permissões** (filtro **Plugin aws-ses**).

![Permissões do plugin por papel](images/permissoes.png)

Os e-mails são globais: quem tem a permissão em uma equipe vê os de todas.

## 4. Configurar

Abra **Integrações › E-mail**, aba **Configuração**.

![Configuração do plugin](images/config.png)

Em **Autenticação na AWS**, escolha como o Plantão365 se identifica para chamar o SES (detalhes em [[Configuracao-AWS]]):

| Modo | Onde usar | Campos |
| --- | --- | --- |
| Role do ambiente (IAM), padrão | na AWS | nenhum |
| Chaves de acesso AWS | qualquer ambiente | Access key ID e Secret access key |
| IAM Roles Anywhere | fora da AWS | ARNs do trust anchor, do profile e da role, certificado e chave privada (PEM) |

Os dois últimos exigem `ENCRYPTION_KEY` no servidor e os acessos de cifrar e decifrar segredos. Segredos são gravados cifrados e não voltam para a tela. Trocar de modo pede confirmação e apaga as credenciais do anterior.

| Campo | Obrigatório | Uso |
| --- | :-: | --- |
| Região do SES | não | região onde o remetente está verificado; sem escolha, usa `AWS_REGION` |
| Configuration set | não | métricas e eventos de entrega; até 64 letras, números, hífen ou sublinhado |
| E-mail do remetente | para o teste | identidade verificada no SES; vazio usa o `SMTP_FROM` da instalação |

Sem remetente no plugin e sem `SMTP_FROM`, os envios falham com "Remetente não configurado".

Valores inválidos são apontados no formulário e **Salvar** fica desabilitado:

![Validação da configuração](images/config-validacao.png)

Use **Testar conexão** antes ou depois de salvar. Ele testa o que está na tela (precisa de `ses:GetAccount`) e informa se o envio está habilitado e se a conta está em sandbox. Não envia e-mail.

![Resultado do teste de conexão](images/config-conexao.png)

## 5. Enviar um teste

Na aba Configuração, clique em **Enviar e-mail de teste**. Informe o destinatário e clique em **Enviar teste**. É uma mensagem real, que também fica registrada na aba E-mails.

![Envio de teste](images/teste-envio.png)

Se o SES recusar, o erro devolvido por ele aparece no aviso:

![Falha no envio de teste](images/teste-falha.png)

O teste exige o remetente salvo no plugin:

![Teste sem remetente](images/teste-sem-remetente.png)

## 6. Visão geral

![Visão geral](images/visao-geral.png)

- **Enviar e-mail de teste**, no cabeçalho, para quem tem `config:manage` e já salvou o remetente.
- Alerta com a quantidade de e-mails com falha (todas as registradas), quando houver.
- **Situação da integração**: modo de autenticação, remetente, região, enviados em 7 dias, último envio com sucesso e **Testar conexão** (`config:manage`).
- Alerta quando o certificado do Roles Anywhere vence em menos de 30 dias ou já venceu.
- **Preparação da integração** (`config:manage`): remetente, região e primeiro envio, cada um **Pronto** ou **Pendente**.
- **Últimos envios** (`email:view`): os 5 mais recentes e **Ver todos os e-mails**.

## 7. E-mails enviados

Antes do primeiro envio:

![Nenhum e-mail](images/emails-vazio.png)

Depois, a aba lista o que passou pelo plugin, do mais recente para o mais antigo (até 500 registros), com data, destinatário, título, situação (**Enviando**, **Enviado** ou **Falhou**) e número de tentativas.

![Lista de e-mails](images/emails-lista.png)

A busca procura em destinatário e título. Há filtros por situação e por período (7 ou 30 dias).

![Filtro por falhas](images/emails-filtro.png)

E-mails enviados antes da ativação não aparecem, e ainda não há expurgo automático.

## 8. Detalhe e reenvio

**Ver** abre o registro. Em um envio com falha aparecem o erro, a orientação em **Como resolver** e o botão **Reenviar**.

![E-mail com falha](images/email-detalhe-falha.png)

O quadro **Conteúdo** só aparece para quem tem `email-content:view`. A mensagem é exibida em um quadro isolado, sem executar scripts.

![E-mail enviado, com o conteúdo](images/email-detalhe-enviado.png)

Na lista, **Reenviar falhas** dispara de uma vez as falhas carregadas, mesmo com filtro aplicado, depois da confirmação.

![Confirmação do reenvio em lote](images/emails-reenviar-confirmacao.png)

Depois de um reenvio manual bem-sucedido, a mesma mensagem não sai de novo por 24 horas.

## 9. Se algo falhar

- Falha de envio: o Plantão365 tenta de novo, como no SMTP.
- Plugin habilitado que não carrega: os e-mails ficam pendentes e **não** saem por SMTP.
- O aviso do app "A funcionalidade de envio de e-mails não está ativa" olha só `SMTP_HOST` e `SMTP_FROM`. Ele continua aparecendo sem essas variáveis, mesmo com o plugin enviando.

| Erro no registro | O que fazer |
| --- | --- |
| `AccessDenied...` | ajuste a política da role (`ses:SendEmail`) e reenvie |
| `MessageRejected` / `not verified` | verifique a identidade do remetente (e a do destinatário, em sandbox) |
| erro de credenciais | confira a role da task ou da instância |
| `Remetente não configurado` | preencha o remetente na aba Configuração |

## 10. Desabilitar ou remover

A entrega volta ao SMTP. Sem SMTP configurado, o app volta a só registrar o e-mail em log, sem enviar.
