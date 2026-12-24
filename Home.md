<p align="center"><img src="images/aws-ses-icon.png" width="96" alt="Plantão365 + Amazon SES" /></p>

# E-mail pelo Amazon SES

Plugin do [Plantão365](https://github.com/plantao365/app) que entrega os e-mails do app pela **API do Amazon SES**, no lugar do SMTP, sem usuário e senha.

![Visão geral do plugin](images/visao-geral.png)

## Documentação

| Página | Para quem | Conteúdo |
| --- | --- | --- |
| [[Documentacao-Funcional]] | quem administra a instalação | instalação, permissões e cada tela, com capturas |
| [[Configuracao-AWS]] | quem instala | role e credenciais no ECS, EC2, EKS e fora da AWS |
| [[Documentacao-Tecnica]] | quem instala, opera ou desenvolve | arquitetura, permissões AWS, build e solução de problemas |

## Em resumo

- Menu **Integrações › E-mail**, com as abas **Visão geral**, **E-mails** e **Configuração**.
- Autenticação pela role da task ou da instância: não há usuário, senha ou chave para digitar.
- Cada mensagem é gravada antes do envio e pode ser consultada; as que falharam podem ser reenviadas.
- Acesso por quatro permissões, atribuídas aos papéis.

## Disponibilidade

A versão **1.3.0** está publicada nos [releases](https://github.com/plantao365/aws-ses-plugin/releases/latest). Exige o contrato de plugins `^2.10.0`, presente no Plantão365 **2.13.0** ou mais novo. As capturas desta wiki usam um SES simulado. O envio pelo SES real foi confirmado em 23/12/2026, com a role da task no ECS.

## Sobre os prints

Capturados em 24/12/2026 em um ambiente local descartável, com o plugin **1.3.0** e o Plantão365 **2.15.0**, logado com a conta master. O SES é simulado e os nomes, e-mails e envios são fictícios. Os avisos de configuração próprios do ambiente local foram ocultados.

## Links

- [Repositório](https://github.com/plantao365/aws-ses-plugin)
- [Releases](https://github.com/plantao365/aws-ses-plugin/releases)
- [Plugins no Plantão365](https://github.com/plantao365/app/wiki/Plugins) e [guia do autor](https://github.com/plantao365/app/wiki/Plugins-Guia-do-Autor)
