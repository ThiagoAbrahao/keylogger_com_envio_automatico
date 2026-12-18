# Keylogger com Envio Automático

Projeto de estudo em segurança da informação focado na compreensão de mecanismos de captura de eventos de teclado e rotinas de exfiltração/envio automatizado de logs, desenvolvido para análise em ambiente controlado e fins acadêmicos.

> **Aviso Legal / Uso Ético:** Este repositório tem finalidade estritamente educacional e de pesquisa em cibersegurança (ex.: detecção, resposta a incidentes e análise comportamental). Não utilize este código em sistemas ou dispositivos sem autorização expressa e documentada do proprietário.

## Objetivos do Projeto

- Estudar o ciclo de captura de entradas e persistência temporária de registros.
- Analisar como canais automatizados de envio se comportam em testes de laboratório.
- Servir como base para contramedidas (regras de detecção, monitoramento de processos e bloqueio de saída).

## Estrutura do Repositório

Consulte a árvore de arquivos atual diretamente na aba **Code** do GitHub para verificar os nomes exatos dos scripts, configurações e eventuais arquivos de exemplo.

## Pré-requisitos e Execução em Laboratório

1. Clone o repositório em uma máquina virtual isolada (sem acesso a credenciais reais ou rede corporativa):
   ```bash
   git clone [https://github.com/ThiagoAbrahao/keylogger_com_envio_automatico.git](https://github.com/ThiagoAbrahao/keylogger_com_envio_automatico.git)
   cd keylogger_com_envio_automatico

## Considerações de Segurança e Mitigação
   
-Monitoramento de APIs e hooks: EDRs e sistemas operacionais modernos monitoram hooks globais de entrada e injeção entre processos.

-Controle de egress (DLP / Firewall): Restringir destinos de rede e exigir autenticação/TLS reduz o risco de exfiltração não autorizada.

-Higiene de credenciais: Nunca faça commit de tokens, senhas SMTP, webhooks ou chaves de API no repositório; use variáveis de ambiente ou cofres de segredos.
