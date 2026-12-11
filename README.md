# Integrador Telegram BRS12 — Bridge de agentes

Projeto público para transformar o Telegram em uma interface segura para
agentes executados localmente, começando pelo Codex CLI.

## Direção atual

O primeiro MVP será uma aplicação local que:

1. consulta mensagens de uma instância bot no Integrador Telegram;
2. inicia ou retoma `codex exec --json` no workspace autorizado;
3. acompanha os eventos do processo;
4. devolve status e resposta final ao Telegram;
5. preserva sessões, idempotência e limites de permissão.

O projeto não pretende reimplementar Codex, terminal, Git, Docker ou SSH.

## Documentação

| Documento | Finalidade |
|---|---|
| [`docs/ARQUITETURA_BRIDGE_LOCAL_CODEX.md`](docs/ARQUITETURA_BRIDGE_LOCAL_CODEX.md) | Arquitetura, segurança e escopo do bridge local |
| [`BACKLOG.md`](BACKLOG.md) | Proposta original de MCP remoto e evoluções futuras |

## Segurança

O repositório é público. Não versione `.env`, tokens, segredos HMAC, IDs de chat,
sessões, bancos locais, logs ou chaves. O `.gitignore` cobre o estado operacional
previsto; cada integração deve usar credencial própria com escopo mínimo.
