# Arquitetura — Bridge local entre Telegram e Codex CLI

Status: **proposta para o primeiro MVP**

Revisão: **2026-08-10**

## 1. Objetivo

Transformar um bot do Telegram em uma interface alternativa para um Codex CLI
executado na máquina do usuário. O projeto não implementa outro agente, shell,
cliente SSH ou ferramenta de edição. Ele cuida somente de transportar mensagens,
controlar o processo local do Codex, manter a associação das sessões e devolver
resultados ao Telegram.

```text
Telegram
   -> Integrador Telegram BRS12
   -> bridge instalado na máquina do usuário
   -> codex exec
   -> bridge
   -> Integrador Telegram BRS12
   -> Telegram
```

## 2. Decisão de arquitetura

O MVP será uma aplicação local. Não começará por MCP nem por um Agent Gateway
multiusuário hospedado.

Um servidor MCP é útil para o caminho inverso — uma sessão de Codex ou Claude
consultar e controlar o Telegram — mas não é necessário para fazer uma mensagem
do Telegram iniciar ou retomar um processo Codex local.

O bridge deve usar a interface não interativa do Codex:

```bash
codex exec --json -C /caminho/do/workspace "analise este projeto"
```

Não deve automatizar a interface visual de CMD, PowerShell ou Bash. O JSONL de
`codex exec --json` permite identificar início da thread, progresso, comandos,
alterações, erros e resposta final sem interpretar cores ou sequências de
terminal.

## 3. Responsabilidades

### Integrador Telegram

- manter a instância bot autorizada;
- persistir mensagens recebidas e enviadas;
- oferecer API autenticada por token restrito;
- confirmar o resultado definitivo dos envios;
- aplicar idempotência, rate limit e auditoria;
- opcionalmente enviar webhooks quando houver receptor público.

### Bridge local

- consultar mensagens novas no Integrador;
- aceitar somente chats e usuários permitidos;
- deduplicar cada mensagem recebida;
- escolher o workspace associado ao chat;
- iniciar, retomar, acompanhar e cancelar o Codex;
- resumir progresso para o Telegram;
- enviar a resposta final pelo Integrador;
- manter estado local mínimo e nunca versionar credenciais.

### Codex CLI

- interpretar a solicitação;
- ler e alterar arquivos conforme o sandbox concedido;
- executar testes, Git, Docker, MCPs e ferramentas já configuradas;
- usar SSH quando disponível e autorizado no ambiente local;
- produzir eventos JSONL e a resposta final;
- persistir e retomar sua própria thread.

O bridge não reimplementa nenhuma dessas capacidades.

## 4. Continuidade da conversa

Na primeira mensagem, o bridge inicia uma execução e captura o ID da thread:

```bash
codex exec --json -C C:\projetos\meu-projeto "analise o erro"
```

O armazenamento local mantém a associação:

```text
instância Telegram + chat + workspace -> thread Codex
```

Mensagens posteriores retomam a thread:

```bash
codex exec resume THREAD_ID --json "pode corrigir"
```

Comandos do bot propostos:

| Comando | Ação |
|---|---|
| `/status` | mostra workspace, thread e execução atual |
| `/workspaces` | lista somente diretórios previamente autorizados |
| `/use <nome>` | troca o workspace ativo |
| `/new` | encerra a associação e inicia nova thread |
| `/cancel` | interrompe o processo atual |
| `/approve` | confirma um plano pendente |

## 5. Recebimento local

Uma máquina local normalmente não possui URL HTTPS pública. O primeiro MVP deve
usar polling autenticado da lista de mensagens do Integrador e salvar um cursor
local. Cada mensagem é deduplicada pelo identificador persistido no Integrador.

Evoluções possíveis:

1. Cloudflare Tunnel para entregar webhook diretamente ao computador;
2. pequeno relay na nuvem com conexão WebSocket de saída iniciada pelo bridge;
3. endpoint de long polling/ACK no Integrador.

Polling é suficiente para validar a experiência inicial e evita infraestrutura
nova.

## 6. Execução e progresso

O bridge inicia `codex exec --json` como subprocesso e lê `stdout` e `stderr`
continuamente. Eventos internos não devem ser copiados integralmente para o
Telegram. O usuário recebe apenas atualizações úteis, preferencialmente editando
uma única mensagem de status:

```text
Codex iniciou a análise
Lendo arquivos
Executando testes
Alterando 2 arquivos
Concluído
```

Ao final, a resposta natural do Codex é enviada como nova mensagem. Textos acima
do limite do Telegram devem ser divididos de forma determinística. Arquivos e
imagens ficam para uma fase posterior.

## 7. Permissões

O produto deve oferecer perfis explícitos.

### Consulta

```bash
codex exec --sandbox read-only
```

Indicado para análise e explicação.

### Trabalho normal

```bash
codex exec --sandbox workspace-write
```

Pode alterar somente o workspace permitido. Este é o padrão recomendado.

### Controle total

```bash
codex exec --yolo
```

`--yolo` desabilita aprovações e sandbox. Só pode ser habilitado explicitamente
em VM, container, runner dedicado ou conta de sistema sem privilégios. Não deve
ser o padrão de instalação.

Com `--yolo`, não existe aprovação prévia: o comando pode apagar arquivos ou
alterar um servidor antes de o bridge reportar o evento. Auditoria posterior não
substitui autorização.

## 8. Aprovação pelo Telegram

### MVP

Para operações sensíveis, usar dois turnos:

1. Codex roda em modo de análise e devolve um plano sem alterar nada;
2. o bridge apresenta botões `Executar` e `Cancelar`;
3. depois da aprovação, a thread é retomada com `workspace-write`.

### Evolução

Usar Codex SDK ou app-server para transformar solicitações de aprovação em
callbacks do Telegram, permitindo aprovar comandos individualmente. O app-server
não deve ser exposto diretamente à internet.

## 9. SSH

O bridge não implementa SSH. O Codex usa o cliente e a configuração da conta que
executa o serviço:

- `~/.ssh/config` e chaves no Linux;
- perfil OpenSSH e Credential Manager no Windows;
- hosts, MCPs e scripts já disponíveis na máquina.

O serviço deve rodar como usuário sem privilégios. Em Windows, `LocalSystem` não
herda automaticamente as chaves e configurações do usuário interativo. Hosts de
produção devem exigir planejamento e aprovação, mesmo que homologação seja
automática.

## 10. Segurança mínima

- começar com bot, não conta pessoal;
- allowlist de Telegram user ID e chat ID;
- um token do Integrador dedicado, com menor escopo possível;
- token e IDs somente no `.env` ou cofre local;
- workspaces cadastrados por caminho absoluto, sem aceitar caminho livre no chat;
- uma execução ativa por chat/workspace;
- idempotência no recebimento e no envio;
- timeout e cancelamento de subprocesso;
- limite de tamanho das mensagens e da saída acumulada;
- redaction de tokens, chaves, telefones e conteúdo sensível nos logs;
- nunca enviar raciocínio interno bruto ao Telegram;
- Git e backup antes de habilitar escrita;
- `--yolo` desligado por padrão.

Mensagens, arquivos e saídas do repositório são entradas não confiáveis e podem
conter prompt injection. O escopo do sandbox e a allowlist não podem depender
somente da decisão do modelo.

## 11. Linux e Windows

### Linux

- processo por usuário via `systemd --user` ou serviço dedicado;
- configuração restrita em arquivo local;
- logs no `journald` sem conteúdo sensível;
- reinício automático;
- usuário sem `sudo`;
- acesso SSH apenas aos hosts necessários.

### Windows

- primeiro MVP executável no terminal do usuário;
- evolução para Windows Service na conta apropriada;
- configuração no perfil do usuário;
- segredos no Credential Manager;
- logs restritos;
- encerramento controlado da árvore de processos Codex.

## 12. Estrutura proposta

```text
integrador-telegram-brs12/
├── bridge/
│   ├── integrador_client
│   ├── message_poller
│   ├── codex_process
│   ├── session_store
│   ├── event_renderer
│   └── approval_handler
├── config/
├── docs/
├── installers/
│   ├── linux-systemd
│   └── windows-service
└── tests/
```

Estado local ignorado pelo Git:

- tokens e `.env`;
- banco SQLite;
- threads e JSONL;
- logs;
- arquivos temporários;
- credenciais e chaves.

## 13. Escopo do primeiro teste

1. uma instância bot já autorizada;
2. um usuário e chat permitidos;
3. execução manual do bridge local;
4. polling de novas mensagens;
5. um workspace cadastrado;
6. `workspace-write` como limite máximo;
7. início e retomada da thread Codex;
8. status, resposta final e cancelamento pelo Telegram;
9. SQLite para cursor e associação da thread;
10. teste em Linux primeiro e Windows em seguida.

MCP, multiusuário, cobrança, UI web e relay público não fazem parte desse MVP.

