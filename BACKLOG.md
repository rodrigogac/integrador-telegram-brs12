# Backlog — Integrador Telegram BRS12 MCP

Status: **ideia preservada como evolução; MVP local definido em 2026-08-10**  
Registrado em: 2026-08-08  
Revisado em: 2026-08-10

> **Decisão posterior:** este arquivo registra a proposta original de MCP
> remoto. O primeiro MVP passou a ser um bridge local entre Telegram e
> `codex exec --json`, documentado em
> [`docs/ARQUITETURA_BRIDGE_LOCAL_CODEX.md`](docs/ARQUITETURA_BRIDGE_LOCAL_CODEX.md).
> O MCP permanece no roadmap como interface complementar, não como requisito
> para o teste inicial.

## Visão do produto

Criar um servidor MCP remoto e público que permita a uma pessoa usar Claude Code,
Codex ou outro cliente compatível para interagir com a própria conta do Telegram
por meio do Integrador Telegram da BRS12.

O objetivo inicial não é hospedar um LLM nem criar um agente autônomo. Cada
usuário utiliza seu próprio cliente e sua própria assinatura ou configuração de
LLM. A BRS12 disponibiliza a conexão segura entre esse cliente e o Telegram.

Fluxo pretendido:

1. A pessoa conecta seu telefone ou bot no Integrador Telegram.
2. Autoriza o Agent Gateway com acesso limitado a uma instância.
3. Instala o MCP remoto em seu Claude Code, Codex ou outro cliente MCP.
4. Realiza o login e concede os escopos necessários.
5. Passa a consultar e enviar mensagens usando linguagem natural no seu cliente
   de IA.

```text
Pessoa → Claude/Codex → MCP BRS12 → Integrador Telegram → Telegram
```

Exemplos de uso:

- "Mostre minhas conversas recentes no Telegram."
- "Leia as últimas mensagens do Renato."
- "Envie ao Renato dizendo que chegarei às 18h."
- "Responda à última mensagem recebida."

## Escopo do primeiro MVP

- Servidor MCP remoto usando o transporte HTTP recomendado pelo protocolo.
- Autorização de cada cliente para uma instância específica do Integrador.
- Escopos separados para leitura, envio e mídia.
- Revogação do acesso concedido.
- Auditoria das operações executadas pelo MCP.
- Documentação de instalação para Claude Code, Codex e clientes compatíveis.
- Ferramentas iniciais:
  - listar conversas;
  - consultar uma conversa;
  - consultar mensagens;
  - resolver destinatário com confirmação de identidade;
  - enviar mensagem;
  - responder a uma mensagem;
  - enviar mídia, se o contrato atual do Integrador permitir com segurança.

Não faz parte do primeiro MVP:

- executar ou pagar pelo LLM do usuário;
- responder automaticamente a todo webhook recebido;
- manter um agente autônomo ativo 24 horas;
- cobrança, assinatura ou planos comerciais;
- disponibilizar ao LLM ações administrativas perigosas, como excluir instância,
  desconectar conta, autorizar telefone ou manipular códigos de login.

## Autorização e segurança

O cliente MCP não deve receber credenciais administrativas nem arquivos de
sessão TDLib. A autorização deve ser vinculada a:

- usuário;
- cliente MCP;
- instância Telegram;
- escopos concedidos;
- data de criação, expiração e revogação.

Requisitos mínimos:

- HTTPS obrigatório em produção;
- OAuth para clientes remotos quando a compatibilidade for validada;
- tokens curtos, revogáveis e com escopo mínimo;
- nunca repassar o token MCP diretamente como token interno do Integrador;
- rate limiting e trilha de auditoria;
- confirmação da identidade antes do envio;
- idempotência nas operações de envio;
- proteção contra exposição de telefone, conteúdo, tokens e credenciais em logs;
- nenhum acesso entre instâncias ou usuários diferentes.

## Conta pessoal e bot

Os dois tipos podem ser suportados, mas atendem a finalidades diferentes.

### Conta pessoal

Adequada para o usuário pedir ao Claude ou Codex que consulte e gerencie suas
próprias conversas. É uma integração poderosa e exige escopos restritos, porque
a sessão TDLib pode representar acesso amplo à conta.

### Bot

Mais seguro para criar uma interface de conversa com um assistente. O bot acessa
somente as conversas em que participa, possui token revogável e deixa evidente
que a resposta veio de uma automação.

Recomendação inicial:

- suportar conta pessoal no MCP para leitura e controle solicitado pelo usuário;
- preferir bot em uma futura experiência na qual o Telegram substitua a
  interface de conversa com um assistente.

## Evolução futura: conversar com o agente pelo Telegram

Uma segunda fase poderá permitir que uma mensagem recebida no Telegram acione
um agente e que a resposta retorne ao mesmo chat:

```text
Telegram → webhook → relay do agente → Claude/Codex/LLM → resposta → Telegram
```

Essa fase é diferente do MCP inicial. Um servidor MCP disponibiliza ferramentas,
mas não desperta sozinho uma sessão do Claude ou Codex quando chega uma mensagem.
Será necessário um processo de relay que:

- receba e valide o webhook;
- identifique usuário, instância e conversa;
- desperte ou retome uma sessão do cliente de IA;
- preserve o contexto ou reconstrua o contexto necessário;
- envie a resposta pelo Integrador;
- trate duplicidade, falha, timeout e auditoria.

Também não se deve prometer que o usuário conversará automaticamente com a mesma
sessão aberta anteriormente neste chat. Isso dependerá da capacidade do cliente
de persistir e retomar a sessão ou de a aplicação reconstruir seu contexto.

## Modelo de distribuição

Direção inicial:

- repositório público;
- serviço gratuito durante a validação;
- cada pessoa usa seu próprio cliente e provedor de LLM;
- o MCP da BRS12 fornece somente a ponte segura para o Integrador Telegram.

Possíveis evoluções, sem compromisso nesta fase:

- pacote self-hosted;
- serviço MCP remoto hospedado pela BRS12;
- planos pagos por instância ou uso;
- recursos adicionais para equipes e automações.

## Decisões pendentes antes da implementação

- Definir o domínio público do MCP.
- Escolher SDK e linguagem do servidor.
- Confirmar o fluxo OAuth suportado por Claude Code, Codex e demais clientes.
- Definir se o primeiro lançamento aceita conta pessoal, bot ou ambos.
- Definir os escopos e o contrato exato das ferramentas MCP.
- Decidir se a autorização será administrada no Integrador atual ou neste novo
  serviço.
- Elaborar modelo de ameaças e critérios de aceite do MVP.
- Validar limites de uso e política de privacidade para o serviço gratuito.

## Ordem sugerida quando o desenvolvimento for retomado

1. Escrever a especificação técnica e o modelo de ameaças.
2. Confirmar e documentar os endpoints necessários no Integrador Telegram.
3. Criar uma prova de conceito local com leitura de conversas.
4. Adicionar resolução segura de destinatário e envio de texto.
5. Implementar autorização remota, escopos e revogação.
6. Testar com Claude Code e Codex.
7. Publicar documentação de instalação e uso.
8. Somente depois avaliar o relay para conversar diretamente pelo Telegram.
