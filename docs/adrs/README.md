# Architectural Decision Records

Este diretório armazena os ADRs (Architectural Decision Records) do projeto, no formato MADR.
Cada decisão arquitetural relevante deve ser registrada aqui em arquivos individuais,
nomeados sequencialmente no padrão `ADR-NNN-titulo-em-kebab-case.md`.

## Índice

| Número | Título | Status | Link |
|---|---|---|---|
| ADR-001 | Padrão Outbox no MySQL, na mesma transação da mudança de status | Aceito | [ADR-001](ADR-001-padrao-outbox-no-mysql-na-transacao-de-status.md) |
| ADR-002 | Worker em processo separado, lendo a outbox por polling | Aceito | [ADR-002](ADR-002-worker-em-processo-separado-com-polling.md) |
| ADR-003 | Política de retry com backoff exponencial e DLQ em tabela separada | Aceito | [ADR-003](ADR-003-retry-com-backoff-e-dlq-em-tabela-separada.md) |
| ADR-004 | Autenticação HMAC-SHA256 com secret por endpoint e rotação | Aceito | [ADR-004](ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md) |
| ADR-005 | Garantia de entrega at-least-once com X-Event-Id | Aceito | [ADR-005](ADR-005-garantia-at-least-once-com-x-event-id.md) |
| ADR-006 | Reuso dos padrões existentes do projeto | Aceito | [ADR-006](ADR-006-reuso-dos-padroes-existentes-do-projeto.md) |
| ADR-007 | Snapshot do payload do evento na inserção da outbox | Aceito | [ADR-007](ADR-007-snapshot-do-payload-na-insercao-da-outbox.md) |
| ADR-008 | Integração entre orders e webhooks por função que recebe a transação corrente | Aceito | [ADR-008](ADR-008-integracao-orders-webhooks-por-funcao-na-transacao.md) |
