# FDD: Sistema de Webhooks de Notificação de Pedidos

Versão: 1.0 | Data: 2026-12-08 | Responsável: Cleber Xavier

Origem: reunião técnica de quinta-feira (data não registrada na transcrição)

Documentos relacionados:
- [RFC: Sistema de Webhooks de Notificação de Pedidos](RFC.md)
- [ADR-001: Padrão Outbox no MySQL, na mesma transação da mudança de status](adrs/ADR-001-padrao-outbox-no-mysql-na-transacao-de-status.md)
- [ADR-002: Worker em processo separado, lendo a outbox por polling](adrs/ADR-002-worker-em-processo-separado-com-polling.md)
- [ADR-003: Política de retry com backoff exponencial e DLQ em tabela separada](adrs/ADR-003-retry-com-backoff-e-dlq-em-tabela-separada.md)
- [ADR-004: Autenticação HMAC-SHA256 com secret por endpoint e rotação](adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md)
- [ADR-005: Garantia de entrega at-least-once com X-Event-Id](adrs/ADR-005-garantia-at-least-once-com-x-event-id.md)
- [ADR-006: Reuso dos padrões existentes do projeto](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)
- [ADR-007: Snapshot do payload do evento na inserção da outbox](adrs/ADR-007-snapshot-do-payload-na-insercao-da-outbox.md)
- [ADR-008: Integração entre orders e webhooks por função que recebe a transação corrente](adrs/ADR-008-integracao-orders-webhooks-por-funcao-na-transacao.md)

Convenções deste documento: falas da reunião aparecem como [hh:mm] Nome. Tudo o que não está nas fontes aparece como "Hipótese" com um identificador (H1, H2...) definido na seção 1.2 e uma justificativa de uma linha. Arquivos que ainda não existem são marcados como "(novo)".

## 1. Contexto e motivação técnica

**Problema técnico.** Atlas Comercial, MaxDistribuição e Nova Cargo fazem polling em GET /orders para descobrir mudanças de status, o que deixa a integração lenta e cara ([09:00] Marcos). A plataforma precisa avisá-los em menos de 10 segundos ([09:02] Marcos), apenas no sentido plataforma para cliente ([09:02] Marcos; [09:03] Sofia). A mudança de status acontece hoje em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), dentro de um `this.prisma.$transaction` interativo que valida a transição com `canTransition`, debita ou repõe estoque conforme `shouldDebitStock` e `shouldReplenishStock` (`src/modules/orders/order.status.ts`), atualiza `orders` e grava `order_status_history`. Essa transação não pode depender de chamada HTTP ([09:04] Bruno), e não pode existir mudança de status sem evento nem evento de mudança desfeita ([09:40] Bruno; [09:41] Diego). As decisões de arquitetura estão no [RFC](RFC.md) e nos ADRs 001 a 008; este FDD detalha a implementação.

**Atores.**

| Ator | Papel na feature | Origem |
|---|---|---|
| Usuário autenticado (role ADMIN ou OPERATOR) | Mantém a configuração de webhooks e consulta o histórico de entregas | [09:32] Marcos; [09:37] Sofia |
| Usuário com role ADMIN | Executa o replay de eventos da DLQ | [09:36] Sofia; [09:36] Larissa |
| Endpoint HTTPS do cliente B2B | Recebe e valida as chamadas assinadas | [09:20] Sofia; [09:23] Sofia |
| API (`src/server.ts`) | Grava eventos na outbox dentro da transação de status e expõe os endpoints de configuração | [09:06] Diego; [09:27] Bruno |
| Worker (`src/worker.ts` (novo)) | Lê a outbox por polling e entrega os eventos | [09:09] Diego; [09:11] Larissa |
| MySQL 8.0 existente | Guarda configuração, outbox, DLQ e histórico | [09:07] Diego |

**Limites.** Só saída (outbound). Um único worker. Sem infraestrutura nova ([09:07] Larissa; [09:07] Diego). O código atual não tem vínculo entre `User` e `Customer` (`prisma/schema.prisma` define roles apenas ADMIN e OPERATOR), então "usuários que representam o cliente" ([09:32] Marcos) não é verificável pelo sistema nesta fase ([ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)).

**Restrições explícitas.**
- R1. Não subir infraestrutura nova; usar o MySQL existente ([09:07] Larissa; [09:07] Diego).
- R2. MySQL não notifica processo externo; o worker descobre eventos por polling ([09:09] Diego).
- R3. Worker em processo separado, com PrismaClient próprio e a mesma `DATABASE_URL` ([09:11] Diego; [09:30] Bruno).
- R4. Não introduzir logger novo nem bibliotecas novas para o que já existe ([09:29] Bruno; [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)).
- R5. O `customer_id` não vem do JWT, que é do usuário operador ([09:32] Bruno; [09:32] Larissa).
- R6. Revisão de segurança da Sofia sobre HMAC e geração de secret com pelo menos dois dias úteis antes do deploy ([09:46] Sofia).

### 1.1 Premissas sobre o código existente

- P1. O schema Prisma continua sendo a fonte do modelo de dados, com migrations geradas por `npm run db:migrate` (`package.json`).
- P2. Os status de pedido válidos são os do enum `OrderStatus` em `prisma/schema.prisma` (PENDING, PAID, PROCESSING, SHIPPED, DELIVERED, CANCELLED) e as transições são as de `src/modules/orders/order.status.ts`. Nenhuma transição leva a PENDING.
- P3. O worker é implantado como um único processo ([09:12] Diego); escalar para vários workers está adiado ([09:13] Diego).
- P4. A semântica at-least-once e a deduplicação por `X-Event-Id` serão publicadas no portal de desenvolvedor por Marcos ([09:26] Marcos).

### 1.2 Lacunas do RFC e hipóteses adotadas

**Lacunas do RFC (seção "Lacunas identificadas na revisão") e leitura adotada.**

| # | Lacuna do RFC | Leitura adotada neste FDD |
|---|---|---|
| L1 | Escopo da meta de 10 segundos | **H1** |
| L2 | Ordem por pedido com retry | **H2** |
| L3 | Se "5 tentativas" inclui o envio original e qual o papel do status de falha da outbox ao lado da DLQ | **H3** e **H4** |
| L4 | Se o replay da DLQ mantém o identificador original do evento | **H5** |
| L5 | O que exatamente é assinado e quando começa a janela de 24h da rotação | **H6** e **H7** |
| L6 | Se o horário do evento e o do envio são o mesmo, e em que etapa o limite de 64KB gera erro | **H8** e **H9** |
| L7 | Se a criação do pedido gera notificação | **H10** |

**Hipóteses adotadas.**

- **H1. Hipótese:** a meta de 10 segundos vale do commit da mudança de status até a resposta 2xx do cliente na primeira tentativa, com o cliente respondendo normalmente; não vale para entregas com retry. Justificativa: o primeiro intervalo de retry (1 minuto, [09:17] Diego) já excede 10 segundos.
- **H2. Hipótese:** o worker não bloqueia eventos posteriores de um pedido enquanto um evento anterior do mesmo pedido está em backoff; a ordem por `order_id` só é garantida para eventos entregues sem retry, e o cliente pode usar `timestamp` e `to_status` para descartar evento antigo. Justificativa: a reunião garantiu ordem só "enquanto for single-worker" ([09:13] Larissa) e não tratou retry; bloquear atrasaria eventos posteriores em até quase 15h.
- **H3. Hipótese:** "5 tentativas" significa envio original mais 5 retries (6 envios no total). Justificativa: é a única leitura que usa os 5 intervalos 1m/5m/30m/2h/12h e fecha a janela de "quase 15 horas" ([09:17] Diego).
- **H4. Hipótese:** o status "falhou" da outbox ([09:08] Diego) significa "falhou e aguarda a próxima tentativa"; esgotados os envios, a linha sai da outbox e vai para `webhook_dead_letter`. Justificativa: preserva os quatro status citados sem duplicar o papel da DLQ separada ([09:18] Diego).
- **H5. Hipótese:** o replay mantém o `event_id` original; o id da linha da outbox é o próprio `event_id`. Justificativa: a deduplicação ([ADR-005](adrs/ADR-005-garantia-at-least-once-com-x-event-id.md)) e o snapshot ([ADR-007](adrs/ADR-007-snapshot-do-payload-na-insercao-da-outbox.md)) só fazem sentido se o mesmo evento mantiver o mesmo identificador.
- **H6. Hipótese:** o HMAC-SHA256 é calculado sobre os bytes exatos do corpo enviado (o JSON serializado e gravado na outbox), codificado em hex minúsculo no formato `sha256=<hex>`, sem incluir o `X-Timestamp`. Justificativa: "sobre o corpo do request" é a fala que fechou a decisão ([09:22] Sofia); incluir o timestamp fica para a revisão de segurança ([09:46] Sofia).
- **H7. Hipótese:** a janela de 24h começa no pedido de rotação; durante a janela o `X-Signature` leva duas assinaturas separadas por vírgula, a da secret nova primeiro e a da antiga depois. Justificativa: o pedido de rotação é o único instante conhecido pela plataforma, e duas assinaturas são a única forma de clientes migrados e não migrados validarem ao mesmo tempo ([09:21] Sofia).
- **H8. Hipótese:** o `timestamp` do payload é o instante da inserção na outbox (a mudança de status) e o `X-Timestamp` é o instante de cada tentativa de envio, ambos em ISO 8601 UTC. Justificativa: o payload é snapshot gerado na inserção ([09:52] Larissa) e o `X-Timestamp` é "o timestamp do envio" ([09:44] Diego).
- **H9. Hipótese:** o limite de 64KB é de 65.536 bytes do corpo serializado (sem headers) e é verificado na inserção. Se exceder, a mudança de status NÃO é desfeita: o evento é gravado direto em `webhook_dead_letter`, na mesma transação, com motivo `WEBHOOK_PAYLOAD_TOO_LARGE`, sem linha na outbox e sem envio, e um log de erro é emitido. O worker repete a verificação antes de cada envio, de modo que um replay desse registro volta à DLQ sem envio. Justificativa: a notificação não pode travar a mudança de status ([09:04] Bruno) e o evento continua existindo na DLQ, com o erro registrado ([09:24] Larissa: "erro caso ultrapasse").
- **H10. Hipótese:** a criação do pedido (status inicial PENDING, método `create` de `src/modules/orders/order.service.ts`) não gera evento nesta fase; a confirmação fica com Marcos. Justificativa: a reunião tratou só a mudança de status em `changeStatus` ([09:40] Bruno).
- **H11. Hipótese:** o `customerId` vai no body no cadastro e no path na listagem; as demais operações usam o id do webhook. Rotas não nomeadas na reunião: `POST /api/v1/webhooks/:id/rotate-secret` e `GET /api/v1/webhooks/customers/:customerId`. Justificativa: GET não tem body, e o cadastro segue `createOrderSchema`, que já recebe `customerId` no body (`src/modules/orders/order.schemas.ts`).
- **H12. Hipótese:** a lista de status de um webhook é comparada com o `to_status` da transição, e PENDING não é aceito na lista. Justificativa: o exemplo é "quando vira SHIPPED e DELIVERED" ([09:33] Marcos) e nenhuma transição leva a PENDING (P2).
- **H13. Hipótese:** a outbox tem uma linha por par (evento, webhook interessado). Justificativa: status de entrega, retry e `X-Webhook-Id` ([09:44] Sofia) são por endpoint.
- **H14. Hipótese:** `active` é uma flag que suspende envios; DELETE é exclusão lógica (`deletedAt`); evento cujo webhook estiver inativo ou removido no momento do envio vai direto para a DLQ com motivo `WEBHOOK_ENDPOINT_INACTIVE`. Justificativa: preserva o histórico e a DLQ que referenciam o webhook e permite replay após reativação.
- **H15. Hipótese:** o histórico de entregas fica numa tabela nova `webhook_deliveries`, uma linha por tentativa, com cópia do payload e até 4KB do corpo da resposta; `GET /api/v1/webhooks/:id/deliveries` devolve as 100 tentativas mais recentes daquele endpoint, sem paginação. Justificativa: o requisito pede response e tempo de resposta ([09:34] Marcos), que existem por tentativa, e o `:id` da rota identifica o endpoint.
- **H16. Hipótese:** o batch do worker tem 10 eventos, e o intervalo de 2s é contado do fim de um ciclo ao início do próximo. Justificativa: "batch pequeno" ([09:08] Diego) não foi quantificado, e contar do fim evita ciclos sobrepostos.
- **H17. Hipótese:** os eventos de um batch são enviados em sequência, na ordem de `createdAt`. Justificativa: preserva a ordem por `order_id` do single-worker ([09:12] Diego).
- **H18. Hipótese:** uma linha em PROCESSING com `lockedAt` mais antigo que 60 segundos volta para PENDING sem contar tentativa, e uma falha de banco durante o ciclo é registrada em log e o ciclo é repetido no intervalo seguinte, sem encerrar o processo. Justificativa: sem isso, uma queda do worker ou do banco prende eventos ou derruba o envio; o reenvio é aceito pelo at-least-once ([09:24] Diego).
- **H19. Hipótese:** só resposta 2xx é sucesso; 3xx, 4xx, 5xx, erro de rede e timeout são falha com a mesma política de retry. Justificativa: a reunião não diferenciou códigos de resposta.
- **H20. Hipótese:** a secret tem 32 bytes de `crypto.randomBytes` em hex, fica em texto no MySQL e só é devolvida na criação e na rotação. Justificativa: o HMAC exige a secret original; criptografia em repouso não foi discutida e vai para a revisão da Sofia ([09:46] Sofia).
- **H21. Hipótese:** o arquivo de processamento é `src/modules/webhooks/webhook.processor.ts` (novo), resolvendo ABE-02 do inventário. Justificativa: evita confundir com a entry-point `src/worker.ts` ([09:28] Bruno citou os dois nomes).
- **H22. Hipótese:** `publishWebhookEvent` fica em `src/modules/webhooks/webhook.publisher.ts` (novo). Justificativa: isola o ponto de entrada único usado por orders do service HTTP do módulo ([ADR-008](adrs/ADR-008-integracao-orders-webhooks-por-funcao-na-transacao.md)).
- **H23. Hipótese:** os endpoints de configuração usam JSON em camelCase como os demais módulos, a listagem usa `paginated` de `src/shared/http/response.ts` e os erros saem no formato do `errorMiddleware`. Justificativa: reuso de padrões ([ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)).
- **H24. Hipótese:** três variáveis novas no `envSchema` de `src/config/env.ts`: `WEBHOOK_POLL_INTERVAL_MS` (padrão 2000), `WEBHOOK_HTTP_TIMEOUT_MS` (padrão 10000) e `WEBHOOK_BATCH_SIZE` (padrão 10). Justificativa: os valores 2s e 10s foram discutidos ([09:09] Diego; [09:42] Diego) e a configuração do projeto é centralizada nesse arquivo.
- **H25. Hipótese:** métricas são derivadas de logs estruturados e de consultas SQL, sem biblioteca nova; a correlação ponta a ponta usa o `event_id`. Justificativa: não há biblioteca de métricas nem de tracing em `package.json` e não se sobe infraestrutura nova (R1).
- **H26. Hipótese:** o worker usa `logger.child({ component: 'webhook-worker' })`, e a lista `redactPaths` ganha `*.secret` e `*.previousSecret`. Justificativa: `base.service` é fixo como `order-management-api` e o redact atual não cobre secret de webhook (ADR-004, ADR-006).
- **H27. Hipótese:** o replay responde 200, zera as tentativas (novo ciclo de até 6 envios) e marca o registro da DLQ com `replayedAt` e `replayedById`; um segundo replay do mesmo registro responde 409. Justificativa: "recoloca na outbox como pendente" ([09:18] Diego) e a marca evita replay duplicado.
- **H28. Hipótese:** as tabelas novas guardam `orderId` sem chave estrangeira para `orders`. Justificativa: pedidos em PENDING ou CANCELLED podem ser apagados (`OrderService.delete`) e a evidência de entrega não deve sumir junto.
- **H29. Hipótese:** o payload tem um único `event_type`, `order.status_changed`, e o único "campo básico" além dos listados é `total_cents`. Justificativa: são os únicos exemplos citados ([09:43] Diego).
- **H30. Hipótese:** scripts `worker` (`node --env-file=.env dist/worker.js`, com `dist/worker.js` (novo) gerado pelo build) e `worker:dev` (`tsx watch --env-file=.env src/worker.ts`, com `src/worker.ts` (novo)). Justificativa: espelham `start` e `dev` de `package.json`, e `tsconfig.build.json` já compila todo `src/**/*.ts`.
- **H31. Hipótese:** a recusa de URL http sai como `VALIDATION_ERROR`, pelo caminho decidido (schema Zod); o código `WEBHOOK_INVALID_URL` não é emitido por esse caminho. Justificativa: `validate` converte todo `ZodError` em `ValidationError` de código fixo (seção 7.1).
- **H32. Hipótese:** não há endpoint de listagem da DLQ; o ADMIN obtém o id pelo log `webhook_event_dead_lettered` ou por consulta SQL. Justificativa: listagem da DLQ não foi discutida.
- **H33. Hipótese:** limiares de alerta: evento pendente mais antigo com mais de 10s, worker sem log de ciclo por mais de 30s, qualquer entrada nova na DLQ. Justificativa: derivados da meta de 10s ([09:02] Marcos) e do polling de 2s; a reunião não definiu alertas.
- **H34. Hipótese:** o envio HTTP usa o `fetch` nativo do Node com `AbortSignal.timeout`, e HMAC e secret usam o módulo nativo `crypto`. Justificativa: Node >= 20 (`package.json`) já oferece os dois, sem biblioteca nova (R4).

**Em aberto (não foi possível adotar leitura).**
- Q1. Rate limiting de envio por cliente: "observar e decidir depois" ([09:38] Diego; [09:39] Larissa). Nada é implementado nesta fase.
- Q2. Regra de autorização sobre qual usuário gerencia webhooks de qual customer: o CRUD fica aberto a qualquer role autenticada ([09:37] Sofia) e o código não tem vínculo usuário-cliente. H11 define só o formato da requisição.
- Q3. Prazo: "fim de novembro" ([09:45] Marcos) contra três sprints ([09:47] Larissa), com duração de sprint não informada e confirmação pendente com a Atlas ([09:47] Marcos).

## 2. Objetivos técnicos

| # | Objetivo | Medida ou invariante | Referência |
|---|---|---|---|
| O1 | Atomicidade entre status e evento | Para toda transição cujo `to_status` está na lista de algum webhook ativo do customer: commit de `orders` e `order_status_history` se e somente se commit das linhas em `webhook_outbox` (ou, para payload acima de 64KB, do registro em `webhook_dead_letter`, H9). Zero divergências na verificação do critério C2 | [ADR-001](adrs/ADR-001-padrao-outbox-no-mysql-na-transacao-de-status.md); [09:40] Bruno |
| O2 | Isolamento da transação de status | Zero chamadas HTTP dentro de `changeStatus`; indisponibilidade do cliente não altera o resultado de `PATCH /api/v1/orders/:id/status` | [ADR-001](adrs/ADR-001-padrao-outbox-no-mysql-na-transacao-de-status.md); [09:04] Bruno |
| O3 | Latência de notificação | Até 2s entre commit e a coleta pelo worker (um ciclo de polling); ponta a ponta abaixo de 10s na primeira tentativa (H1) | [ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md); [09:02] Marcos; [09:10] Larissa |
| O4 | Fim definido para todo evento | Cada evento termina em DELIVERED ou na DLQ; no máximo 6 envios (H3); última tentativa até 14h36min após a primeira falha (1+5+30+120+720 minutos) | [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq-em-tabela-separada.md); [09:17] Diego |
| O5 | Entrega at-least-once com deduplicação possível | Mesmo `X-Event-Id` em todas as tentativas e no replay (H5) | [ADR-005](adrs/ADR-005-garantia-at-least-once-com-x-event-id.md) |
| O6 | Autenticidade e integridade | 100% das chamadas com `X-Signature` HMAC-SHA256 válido; 100% das URLs cadastradas em https; timeout de 10s por chamada | [ADR-004](adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md); [09:23] Sofia; [09:42] Diego |
| O7 | Payload limitado e estável | Corpo de no máximo 64KB (H9); bytes idênticos entre tentativas e replay | [ADR-007](adrs/ADR-007-snapshot-do-payload-na-insercao-da-outbox.md); [09:24] Larissa |
| O8 | Auditoria do replay | 100% dos replays com log contendo o id do usuário ADMIN | [09:36] Sofia |
| O9 | Sem infraestrutura nova | Zero serviços novos em `docker-compose.yml`; zero dependências novas em `package.json` | R1; R4 |

## 3. Escopo e exclusões

**Dentro do escopo.**
- Tabelas `webhook_endpoints`, `webhook_outbox`, `webhook_dead_letter` e `webhook_deliveries` (seção 5.2).
- Função `publishWebhookEvent` chamada dentro de `changeStatus` ([09:41] Bruno).
- Módulo `src/modules/webhooks` (novo) com controller, service, repository, routes e schemas ([09:27] Bruno).
- Endpoints de cadastro, listagem, edição, remoção, rotação de secret e histórico de entregas ([09:31] Marcos; [09:33] Bruno; [09:21] Sofia; [09:34] Marcos).
- Endpoint de replay da DLQ restrito a ADMIN, com log de auditoria ([09:35] Diego; [09:36] Sofia).
- Worker em `src/worker.ts` (novo) com polling de 2s, timeout de 10s, retry e DLQ ([09:09] Diego; [09:42] Diego; [09:17] Larissa).
- Assinatura HMAC-SHA256 e headers `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id`, `Content-Type` ([09:44] Diego; [09:44] Sofia).
- Logs estruturados e métricas derivadas (seção 8).

**Exclusões.**

| Item | Situação | Origem |
|---|---|---|
| Webhooks de entrada | Fora de escopo | [09:02] Marcos; [09:03] Sofia |
| Aviso por email quando o webhook do cliente falha | Adiado para a próxima fase | [09:37] Larissa |
| Dashboard visual para o cliente | Fora de escopo, projeto do time de frontend | [09:40] Larissa |
| Múltiplos workers (partição por `order_id` ou lock pessimista) | Adiado | [09:13] Diego |
| Arquivamento de linhas entregues da outbox | Fora do escopo da feature | [09:08] Diego |
| Endurecer as roles do CRUD de configuração | Adiado | [09:37] Sofia |
| Items do pedido no payload | Descartado | [09:43] Diego |
| Rate limiting de envio | Em aberto (Q1), não implementado | [09:39] Larissa |
| Evento na criação do pedido | Fora desta fase (H10) | Hipótese H10 |
| Endpoint de listagem da DLQ | Não discutido, não implementado (H32) | Hipótese H32 |
| Circuit breaker, jitter no backoff e diferenciação de códigos HTTP | Não discutidos, não implementados | seção 7.2 |

## 4. Fluxos detalhados e diagramas

### 4.1 Criação do evento na outbox (dentro da transação da mudança de status)

1. O usuário chama `PATCH /api/v1/orders/:id/status`; a rota existente aplica `authenticate` e `validate` (`src/modules/orders/order.routes.ts`).
2. `OrderController.changeStatus` chama `OrderService.changeStatus(id, input, userId)`.
3. Dentro de `this.prisma.$transaction(async (tx) => ...)`: o pedido é lido, a transição é validada com `canTransition`, o estoque é debitado ou reposto quando aplicável, `orders` é atualizado e `order_status_history` recebe a linha nova (comportamento atual).
4. Logo após gravar o histórico e antes de reler o pedido, `changeStatus` chama `publishWebhookEvent(tx, order, from, to)` ([09:41] Bruno; [ADR-008](adrs/ADR-008-integracao-orders-webhooks-por-funcao-na-transacao.md)).
5. `publishWebhookEvent` busca, com o mesmo `tx`, os webhooks do `order.customerId` com `active = true`, `deletedAt = null` e `to` contido em `statuses` (H12, H14).
6. Se nenhum webhook se interessa, retorna sem inserir ([09:34] Bruno).
7. Para cada webhook interessado, gera um UUID (`event_id`, H5) e monta o payload snapshot (H8, H29) com `order.orderNumber`, `order.customerId`, `order.totalCents`, `from` e `to` ([09:52] Larissa).
8. Serializa o payload; se passar de 65.536 bytes, insere o evento direto em `webhook_dead_letter` com `failureReason = WEBHOOK_PAYLOAD_TOO_LARGE`, `attempts = 0` e o mesmo `event_id`, sem linha na outbox e sem lançar erro; a mudança de status segue normalmente (H9).
9. Para os payloads dentro do limite, insere uma linha em `webhook_outbox` por webhook (H13) com `status = PENDING`, `attempts = 0` e `nextAttemptAt = now`.
10. Qualquer erro dos passos 3 a 9 faz o `$transaction` desfazer tudo ([09:40] Bruno); sem erro, o commit grava status, histórico, eventos da outbox e eventual registro de DLQ juntos.
11. Após o commit, a API registra o log `webhook_event_enqueued` para cada evento na outbox e o log de erro `webhook_payload_too_large` para cada evento gravado direto na DLQ (seção 8).

```mermaid
sequenceDiagram
    autonumber
    participant U as Usuário autenticado
    participant OC as OrderController
    participant OS as OrderService.changeStatus
    participant PW as publishWebhookEvent
    participant DB as MySQL (mesma tx)
    U->>OC: PATCH /api/v1/orders/:id/status
    OC->>OS: changeStatus(id, input, userId)
    OS->>DB: BEGIN via $transaction
    OS->>DB: valida transição, estoque, UPDATE orders, INSERT order_status_history
    OS->>PW: publishWebhookEvent(tx, order, from, to)
    PW->>DB: SELECT webhooks ativos do customer que querem to_status
    alt nenhum webhook interessado
        PW-->>OS: retorna sem inserir
    else um ou mais webhooks interessados
        PW->>PW: gera event_id e payload snapshot
        alt payload maior que 64KB
            PW->>DB: INSERT webhook_dead_letter com WEBHOOK_PAYLOAD_TOO_LARGE, sem outbox e sem envio
            PW-->>OS: retorna sem erro, status segue
        else payload dentro do limite
            PW->>DB: INSERT webhook_outbox (uma linha por webhook, PENDING)
        end
    end
    alt algum erro na transação
        DB-->>OS: ROLLBACK de status, histórico, outbox e DLQ
        OS-->>OC: erro tratado pelo errorMiddleware
    else sem erro
        DB-->>OS: COMMIT de status, histórico, outbox e DLQ
        OS-->>OC: pedido atualizado (200)
        OS->>OS: log webhook_payload_too_large (error) se houve evento acima de 64KB
    end
```

### 4.2 Processamento pelo worker (polling e envio)

1. `src/worker.ts` (novo) importa `env`, `prisma` e `logger`, cria o `WebhookProcessor` (H21) e registra SIGINT e SIGTERM no molde de `src/server.ts`.
2. A cada ciclo, devolve para PENDING as linhas em PROCESSING com `lockedAt` mais antigo que 60s (H18).
3. Busca até `WEBHOOK_BATCH_SIZE` linhas com `status` em (PENDING, FAILED) e `nextAttemptAt <= now`, ordenadas por `createdAt` ascendente ([09:09] Diego; H16).
4. Para cada linha, em sequência (H17): atualiza para PROCESSING com `lockedAt = now`.
5. Carrega o webhook. Se estiver inativo ou removido, move o evento para a DLQ com motivo `WEBHOOK_ENDPOINT_INACTIVE` (H14); se o payload passar de 65.536 bytes (caso de replay de registro gravado pela H9), move para a DLQ com motivo `WEBHOOK_PAYLOAD_TOO_LARGE`, sem envio. Nos dois casos segue para a próxima linha.
6. Monta os headers (seção 6.2), assina o corpo gravado com a secret atual e, dentro da janela de 24h, também com a anterior (H6, H7).
7. Faz `POST` na URL com timeout de 10s ([09:42] Diego; H34).
8. Grava uma linha em `webhook_deliveries` com resultado, status HTTP, duração e até 4KB da resposta (H15).
9. Resposta 2xx: marca DELIVERED com `deliveredAt`. Qualquer outro resultado: segue o fluxo 4.3 (H19).
10. Ao fim do batch, registra `webhook_worker_cycle` e espera 2s antes do próximo ciclo (H16).
11. Em SIGTERM ou SIGINT, termina o envio em curso, não inicia novo ciclo e chama `prisma.$disconnect()`.

```mermaid
flowchart TD
    A["Início do ciclo"] --> B["Devolve para PENDING linhas PROCESSING com lockedAt maior que 60s"]
    B --> C["SELECT status em PENDING ou FAILED e nextAttemptAt menor ou igual a agora, ORDER BY createdAt, LIMIT batch"]
    C --> D{"Batch vazio?"}
    D -- Sim --> Z["Log webhook_worker_cycle e espera 2s"]
    D -- Não --> E["Próxima linha: marca PROCESSING e lockedAt"]
    E --> F{"Webhook ativo e payload até 64KB?"}
    F -- Não --> G["Move para DLQ com WEBHOOK_ENDPOINT_INACTIVE ou WEBHOOK_PAYLOAD_TOO_LARGE, sem envio"]
    F -- Sim --> H["Monta headers e assina o corpo gravado"]
    H --> I["POST HTTPS com timeout de 10s"]
    I --> J["INSERT webhook_deliveries"]
    J --> K{"Resposta 2xx?"}
    K -- Sim --> L["Marca DELIVERED e deliveredAt"]
    K -- Não --> M["Fluxo 4.3: retry com backoff"]
    G --> N{"Há mais linhas no batch?"}
    L --> N
    M --> N
    N -- Sim --> E
    N -- Não --> Z
    Z --> A
```

### 4.3 Retry com backoff

Tabela de agendamento (H3), com tempos a partir da falha anterior ([09:17] Diego):

| Envio que falhou | `attempts` após a falha | Próximo passo |
|---|---|---|
| 1 (original) | 1 | FAILED, `nextAttemptAt = agora + 1 min` |
| 2 | 2 | FAILED, `nextAttemptAt = agora + 5 min` |
| 3 | 3 | FAILED, `nextAttemptAt = agora + 30 min` |
| 4 | 4 | FAILED, `nextAttemptAt = agora + 2 h` |
| 5 | 5 | FAILED, `nextAttemptAt = agora + 12 h` |
| 6 | 6 | Move para a DLQ (fluxo 4.4) |

1. O worker recebe falha: timeout de 10s, erro de rede ou resposta fora de 2xx (H19).
2. Incrementa `attempts` e grava `lastError` com o código interno (`WEBHOOK_DELIVERY_TIMEOUT`, `WEBHOOK_DELIVERY_NETWORK_ERROR` ou `WEBHOOK_DELIVERY_HTTP_ERROR`, seção 7.1).
3. `computeNextAttemptAt(attempts, now)` devolve a data do próximo envio ou `null` quando `attempts` chega a 6.
4. Com data: grava `status = FAILED`, `nextAttemptAt` e limpa `lockedAt`; o evento volta a ser elegível no ciclo em que `nextAttemptAt <= now`.
5. Sem data: segue para o fluxo 4.4.
6. Cada falha gera o log `webhook_delivery_failed` com `attempt` e `nextAttemptAt`.

```mermaid
flowchart TD
    A["Envio falhou: timeout, rede ou não 2xx"] --> B["attempts = attempts + 1 e grava lastError"]
    B --> C{"attempts menor que 6?"}
    C -- Sim --> D["Escolhe intervalo pela tabela: 1m, 5m, 30m, 2h, 12h"]
    D --> E["status FAILED, nextAttemptAt = agora + intervalo, lockedAt nulo"]
    E --> F["Log webhook_delivery_failed"]
    F --> G["Elegível no ciclo em que nextAttemptAt for alcançado"]
    C -- Não --> H["Fluxo 4.4: mover para a DLQ"]
```

### 4.4 DLQ e replay manual

**Mover para a DLQ.**
1. Numa transação do worker, insere em `webhook_dead_letter` o `eventId`, `webhookId`, `orderId`, `eventType`, `payload`, `attempts`, `failureReason` e `failedAt` ([09:18] Diego).
2. Na mesma transação, apaga a linha da outbox (H4).
3. Registra o log `webhook_event_dead_lettered` com o id da DLQ, usado pelo ADMIN para o replay (H32).

Exceção: evento com payload acima de 64KB entra na DLQ já na inserção, pela API, dentro da transação de `changeStatus` (fluxo 4.1, passo 8, H9), sem passar pela outbox.

**Replay manual.**
4. O ADMIN chama `POST /api/v1/admin/webhooks/dead-letter/:id/replay`; o router aplica `authenticate` e `requireRole('ADMIN')` ([09:36] Larissa).
5. O service busca o registro; se não existir, lança `WEBHOOK_DEAD_LETTER_NOT_FOUND`; se já tiver `replayedAt`, lança `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` (H27).
6. Numa transação: insere em `webhook_outbox` com `id = eventId` (H5), o mesmo `payload`, `status = PENDING`, `attempts = 0` e `nextAttemptAt = now`; marca a DLQ com `replayedAt` e `replayedById`.
7. Registra o log de auditoria `webhook_dead_letter_replayed` com `userId` do JWT ([09:36] Sofia).
8. O worker reenvia pelo fluxo 4.2. Se falhar de novo nos 6 envios, um novo registro de DLQ é criado com o mesmo `eventId`.

```mermaid
sequenceDiagram
    autonumber
    participant W as Worker
    participant DB as MySQL
    participant A as Usuário ADMIN
    participant API as API (rota admin)
    W->>DB: BEGIN
    W->>DB: INSERT webhook_dead_letter (payload, failureReason, failedAt)
    W->>DB: DELETE webhook_outbox da linha esgotada
    W->>DB: COMMIT
    W->>W: log webhook_event_dead_lettered
    A->>API: POST /api/v1/admin/webhooks/dead-letter/:id/replay
    API->>API: authenticate e requireRole ADMIN
    alt role diferente de ADMIN
        API-->>A: 403 FORBIDDEN
    else ADMIN
        API->>DB: SELECT webhook_dead_letter por id
        alt não encontrado
            API-->>A: 404 WEBHOOK_DEAD_LETTER_NOT_FOUND
        else já reprocessado
            API-->>A: 409 WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED
        else pendente de replay
            API->>DB: BEGIN, INSERT webhook_outbox id = eventId PENDING, UPDATE replayedAt e replayedById, COMMIT
            API->>API: log webhook_dead_letter_replayed com userId
            API-->>A: 200 com eventId e status PENDING
        end
    end
    W->>DB: próximo ciclo lê o evento pendente (fluxo 4.2)
```

## 5. Integração com o sistema existente

### 5.1 Arquivos existentes afetados e novos

| Arquivo | O que muda | Como o módulo de webhooks se integra |
|---|---|---|
| `src/modules/orders/order.service.ts` | Em `changeStatus`, uma chamada nova logo após `tx.orderStatusHistory.create` e antes da releitura do pedido: `await publishWebhookEvent(tx, order, from, to)`. O construtor de `OrderService` não muda. `create` não muda (H10) | A função recebe o `Prisma.TransactionClient` já usado por `debitStock` e `replenishStock` (o alias `TxClient` do arquivo), então a inserção entra no mesmo `$transaction` ([ADR-008](adrs/ADR-008-integracao-orders-webhooks-por-funcao-na-transacao.md)). O `order` lido no início da transação tem `orderNumber`, `customerId` e `totalCents`, suficientes para o snapshot |
| `src/app.ts` | Em `buildControllers`, instancia `WebhookRepository(prisma)`, `WebhookService(repository, prisma)` e `WebhookController(service)` e devolve `webhooks` no objeto `Controllers` | Mesmo padrão de injeção por construtor dos outros módulos. A montagem de `OrderService` permanece `new OrderService(orderRepository, prisma)` |
| `src/routes/index.ts` | O tipo `Controllers` ganha `webhooks: WebhookController`; `buildApiRouter` registra `router.use('/webhooks', buildWebhookRouter(controllers.webhooks))` e `router.use('/admin/webhooks', buildWebhookAdminRouter(controllers.webhooks))` | Como o router é montado em `app.use('/api/v1', ...)` em `src/app.ts`, as rotas ficam sob `/api/v1/webhooks` e `/api/v1/admin/webhooks`. Não existe router `/admin` hoje; ele nasce aqui |
| `src/middlewares/auth.middleware.ts` | Sem mudança | `buildWebhookRouter` usa `router.use(authenticate)` como `customer.routes.ts`; `buildWebhookAdminRouter` usa `authenticate` e `requireRole('ADMIN')` como `src/modules/users/user.routes.ts` |
| `src/middlewares/validate.middleware.ts` | Sem mudança | Os schemas Zod do módulo passam por `validate({ body, params })`. A regra https fica no schema ([09:23] Sofia) e sai como `VALIDATION_ERROR` (H31) |
| `src/shared/errors/http-errors.ts` e `src/shared/errors/index.ts` | Novas subclasses `WebhookNotFoundError`, `WebhookCustomerNotFoundError` e `WebhookDeadLetterNotFoundError`, estendendo `AppError` com status 404, e exportadas no `index.ts` | `NotFoundError` fixa o código `NOT_FOUND` e não serve para códigos `WEBHOOK_`. Os demais códigos usam classes existentes que aceitam código: `ConflictError` e `UnprocessableEntityError` (seção 7.1) |
| `src/middlewares/error.middleware.ts` | Sem mudança | Os erros HTTP do módulo são `AppError` e saem como `{ error: { code, message, details } }`. O worker não passa por este middleware e trata seus erros localmente ([ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)) |
| `src/config/env.ts` | Três variáveis novas com padrão no `envSchema` (H24) | O worker importa o mesmo `env`; como o schema exige `JWT_SECRET`, o worker também precisa dessa variável no ambiente |
| `src/config/database.ts` | Sem mudança | O worker importa `prisma` deste arquivo. Como cada processo Node avalia o módulo de novo, essa instância já é própria do worker, com a mesma `DATABASE_URL` ([09:30] Bruno). Chamar `createPrismaClient()` de novo no worker criaria um segundo pool no mesmo processo |
| `src/shared/logger/index.ts` | `redactPaths` ganha `*.secret` e `*.previousSecret` (H26) | O worker usa `logger.child({ component: 'webhook-worker' })`; a API usa o `logger` atual |
| `src/server.ts` | Sem mudança | Serve de molde para `src/worker.ts` (novo) (bootstrap, SIGINT, SIGTERM, `prisma.$disconnect()`, `logger.fatal` em falha de bootstrap) ([09:11] Larissa) |
| `prisma/schema.prisma` | Quatro modelos e dois enums novos (seção 5.2); `Customer` ganha a relação inversa `webhooks WebhookEndpoint[]` | Ids UUID `@db.Char(36)` e `@@map` em snake_case, como os modelos atuais ([09:51] Larissa) |
| `package.json` | Scripts `worker` e `worker:dev` (H30); nenhuma dependência nova | `npm run worker` citado em [09:11] Larissa |
| `tests/setup.ts` | O `beforeEach` passa a limpar `webhookDelivery`, `webhookDeadLetter`, `webhookOutbox` e `webhookEndpoint` antes de `customer` | Sem isso, a chave estrangeira de `webhook_endpoints` para `customers` impede o `deleteMany` de clientes |
| `src/worker.ts` (novo) | Entry-point do worker | Ver fluxo 4.2 |
| `src/modules/webhooks/webhook.controller.ts` (novo) | Handlers no estilo de `CustomerController` (`try`, `next(err)`) | Controller HTTP |
| `src/modules/webhooks/webhook.service.ts` (novo) | Regras de cadastro, rotação, histórico e replay | Service |
| `src/modules/webhooks/webhook.repository.ts` (novo) | Acesso a `webhookEndpoint`, `webhookDeadLetter`, `webhookDelivery` | Repository com `PrismaClient` no construtor |
| `src/modules/webhooks/webhook.routes.ts` (novo) | `buildWebhookRouter` e `buildWebhookAdminRouter` | Routes |
| `src/modules/webhooks/webhook.schemas.ts` (novo) | Schemas Zod de body e params | Schemas |
| `src/modules/webhooks/webhook.publisher.ts` (novo) | `publishWebhookEvent` (H22) | Ponto de entrada usado por orders |
| `src/modules/webhooks/webhook.processor.ts` (novo) | Ciclo do worker (H21) | Usado por `src/worker.ts` |
| `src/modules/webhooks/webhook.signature.ts` (novo) | Geração de secret e assinatura HMAC | Usado pelo service e pelo processor |
| `prisma/migrations/<timestamp>_webhooks/migration.sql` (novo) | Gerado por `npm run db:migrate` | Cria as quatro tabelas |
| `tests/webhooks.test.ts` (novo) | Testes de API e de integração com `changeStatus` | Usa `tests/helpers/factories.ts` existente |

**Assinaturas propostas (sem implementação).**

```ts
// src/modules/webhooks/webhook.publisher.ts (novo)
export async function publishWebhookEvent(
  tx: Prisma.TransactionClient,
  order: Order,
  fromStatus: OrderStatus,
  toStatus: OrderStatus,
): Promise<void>;

// src/modules/webhooks/webhook.signature.ts (novo)
export function generateWebhookSecret(): string;
export function signBody(body: string, secret: string): string; // "sha256=<hex>"
export function buildSignatureHeader(body: string, secrets: string[]): string;

// src/modules/webhooks/webhook.processor.ts (novo)
export function computeNextAttemptAt(attempts: number, now: Date): Date | null;
export class WebhookProcessor {
  constructor(prisma: PrismaClient, logger: Logger, config: { pollIntervalMs: number; httpTimeoutMs: number; batchSize: number });
  start(): void;
  stop(): Promise<void>;
  runCycle(): Promise<void>;
}

// src/modules/webhooks/webhook.service.ts (novo)
export class WebhookService {
  constructor(webhooks: WebhookRepository, prisma: PrismaClient);
  create(input: CreateWebhookInput): Promise<WebhookWithSecret>;
  listByCustomer(customerId: string, query: ListWebhooksQuery): Promise<PaginatedResponse<PublicWebhook>>;
  update(id: string, input: UpdateWebhookInput): Promise<PublicWebhook>;
  remove(id: string): Promise<void>;
  rotateSecret(id: string): Promise<RotatedSecret>;
  listDeliveries(id: string): Promise<{ data: WebhookDeliveryView[] }>;
  replayDeadLetter(deadLetterId: string, adminUserId: string): Promise<ReplayResult>;
}
```

### 5.2 Modelo de dados proposto

Cada campo traz no comentário "discutido" com a origem ou o identificador da hipótese.

```prisma
enum WebhookOutboxStatus {
  PENDING     // discutido: "pendente" [09:08] Diego
  PROCESSING  // discutido: "processando" [09:08] Diego
  FAILED      // discutido: "falhou" [09:08] Diego; semântica em H4
  DELIVERED   // discutido: "entregue" [09:08] Diego
}

model WebhookEndpoint {
  id                      String    @id @default(uuid()) @db.Char(36) // discutido: padrão UUID [09:51] Larissa
  customerId              String    @db.Char(36)                      // discutido: [09:21] Bruno
  url                     String    @db.VarChar(2048)                 // discutido: [09:21] Bruno; tamanho Hipótese H23
  secret                  String    @db.VarChar(128)                  // discutido: [09:21] Sofia; formato Hipótese H20
  previousSecret          String?   @db.VarChar(128)                  // Hipótese H7 (rotação [09:21] Sofia)
  previousSecretExpiresAt DateTime?                                   // Hipótese H7
  statuses                Json                                        // discutido: lista de status [09:33] Marcos; tipo Json Hipótese H12
  active                  Boolean   @default(true)                    // discutido: "estado ativo" [09:21] Bruno; semântica H14
  deletedAt               DateTime?                                   // Hipótese H14
  createdAt               DateTime  @default(now())                   // Hipótese H23 (padrão dos modelos)
  updatedAt               DateTime  @updatedAt                        // Hipótese H23 (padrão dos modelos)

  customer   Customer            @relation(fields: [customerId], references: [id])
  outbox     WebhookOutbox[]
  deadLetter WebhookDeadLetter[]
  deliveries WebhookDelivery[]

  @@index([customerId]) // Hipótese H11 (listagem por customer)
  @@map("webhook_endpoints")
}

model WebhookOutbox {
  id            String              @id @db.Char(36)              // discutido: UUID que é o event_id [09:25] Diego; [09:51] Larissa; igualdade H5
  webhookId     String              @db.Char(36)                  // Hipótese H13
  orderId       String              @db.Char(36)                  // discutido: order_id no payload [09:43] Diego; sem FK H28
  eventType     String              @db.VarChar(64)               // discutido: [09:43] Diego
  payload       String              @db.MediumText                // discutido: snapshot [09:52] Larissa; texto serializado H6, H9
  status        WebhookOutboxStatus @default(PENDING)             // discutido: [09:08] Diego
  attempts      Int                 @default(0)                   // Hipótese H3
  nextAttemptAt DateTime            @default(now())               // Hipótese H3 (agenda do backoff)
  lockedAt      DateTime?                                         // Hipótese H18
  lastError     String?             @db.VarChar(1000)             // Hipótese H19
  deliveredAt   DateTime?                                         // Hipótese H25 (métrica de latência)
  createdAt     DateTime            @default(now())               // discutido: [09:08] Diego

  webhook WebhookEndpoint @relation(fields: [webhookId], references: [id])

  @@index([status])                 // discutido: [09:08] Diego
  @@index([createdAt])              // discutido: [09:08] Diego
  @@index([status, nextAttemptAt])  // Hipótese H16 (consulta do ciclo)
  @@index([orderId])                // Hipótese H2 (investigação de ordem)
  @@map("webhook_outbox")
}

model WebhookDeadLetter {
  id            String    @id @default(uuid()) @db.Char(36) // discutido: "Tudo é uuid" [09:51] Larissa
  eventId       String    @db.Char(36)                      // Hipótese H5
  webhookId     String    @db.Char(36)                      // Hipótese H13
  orderId       String    @db.Char(36)                      // Hipótese H28
  eventType     String    @db.VarChar(64)                   // Hipótese H29
  payload       String    @db.MediumText                    // discutido: [09:18] Diego
  attempts      Int                                         // Hipótese H3
  failureReason String    @db.VarChar(1000)                 // discutido: "motivo da falha" [09:18] Diego
  failedAt      DateTime  @default(now())                   // discutido: "timestamp" [09:18] Diego
  replayedAt    DateTime?                                   // Hipótese H27
  replayedById  String?   @db.Char(36)                      // Hipótese H27 (auditoria pedida em [09:36] Sofia)

  webhook WebhookEndpoint @relation(fields: [webhookId], references: [id])

  @@index([eventId])  // Hipótese H5 (rastrear o evento)
  @@index([failedAt]) // Hipótese H25 (métrica de DLQ)
  @@map("webhook_dead_letter")
}

model WebhookDelivery {
  id           String   @id @default(uuid()) @db.Char(36) // Hipótese H15
  webhookId    String   @db.Char(36)                      // Hipótese H15
  eventId      String   @db.Char(36)                      // Hipótese H15
  attempt      Int                                        // Hipótese H15
  success      Boolean                                    // discutido: "sucesso/falha" [09:34] Marcos
  httpStatus   Int?                                       // discutido: "response" [09:34] Marcos
  responseBody String?  @db.Text                          // discutido: "response" [09:34] Marcos; limite 4KB H15
  requestBody  String   @db.MediumText                    // discutido: "payload" [09:34] Marcos; cópia H15
  durationMs   Int                                        // discutido: "tempo de resposta" [09:34] Marcos
  error        String?  @db.VarChar(1000)                 // Hipótese H19
  createdAt    DateTime @default(now())                   // Hipótese H15

  webhook WebhookEndpoint @relation(fields: [webhookId], references: [id])

  @@index([webhookId, createdAt]) // Hipótese H15 (últimas 100 por endpoint)
  @@map("webhook_deliveries")
}
```

Mudança no modelo existente: `Customer` ganha `webhooks WebhookEndpoint[]`, necessária para a relação do Prisma.

## 6. Contratos públicos

Prefixo real: `buildApp` monta o router em `/api/v1` (`src/app.ts`). Toda resposta de erro segue o `errorMiddleware`: `{ "error": { "code": string, "message": string, "details"?: ... } }`. Status comuns a todas as rotas: 401 `UNAUTHORIZED` sem token ou token inválido (`authenticate`); 400 `VALIDATION_ERROR` em falha de schema (`validate`). Ids nos exemplos são ilustrativos.

### 6.1 Endpoints HTTP da API

**E1. Cadastrar webhook** ([09:31] Marcos)
- Método e rota: `POST /api/v1/webhooks`
- Autenticação e role: JWT Bearer; qualquer role autenticada ([09:37] Sofia).
- Semântica: `customerId` no body (H11); `url` obrigatoriamente https ([09:23] Sofia); `statuses` com pelo menos um valor de `OrderStatus` exceto PENDING (H12). A plataforma gera a secret e a devolve só nesta resposta ([09:31] Marcos; H20).

Request:
```json
{
  "customerId": "6f1c2a9e-1b7d-4c3e-9a51-2f0d8e7b4c10",
  "url": "https://hooks.atlas.example/orders",
  "statuses": ["SHIPPED", "DELIVERED"]
}
```
Response 201:
```json
{
  "id": "0b8e6d4a-5c2f-4f7e-8a1d-3e9c7b2a6f55",
  "customerId": "6f1c2a9e-1b7d-4c3e-9a51-2f0d8e7b4c10",
  "url": "https://hooks.atlas.example/orders",
  "statuses": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "9f2c4e7a1b3d5f6e8a0c2e4f6a8b0d1c3e5f7a9b1d3f5e7a9c1e3f5a7b9d1f3e",
  "createdAt": "2026-12-08T13:00:00.000Z",
  "updatedAt": "2026-12-08T13:00:00.000Z"
}
```
Status: 201 criado; 400 `VALIDATION_ERROR` (URL http, status inválido, lista vazia); 401; 404 `WEBHOOK_CUSTOMER_NOT_FOUND`.

**E2. Listar webhooks de um customer** ([09:33] Bruno)
- Método e rota: `GET /api/v1/webhooks/customers/:customerId?page=1&pageSize=20` (H11, H23)
- Autenticação e role: JWT Bearer; qualquer role autenticada.
- Semântica: lista paginada no formato de `paginated`; não inclui `secret` nem `previousSecret`; não inclui webhooks com `deletedAt`.

Request: sem body.

Response 200:
```json
{
  "data": [
    {
      "id": "0b8e6d4a-5c2f-4f7e-8a1d-3e9c7b2a6f55",
      "customerId": "6f1c2a9e-1b7d-4c3e-9a51-2f0d8e7b4c10",
      "url": "https://hooks.atlas.example/orders",
      "statuses": ["SHIPPED", "DELIVERED"],
      "active": true,
      "createdAt": "2026-12-08T13:00:00.000Z",
      "updatedAt": "2026-12-08T13:00:00.000Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```
Status: 200; 400 `VALIDATION_ERROR` (customerId não UUID); 401; 404 `WEBHOOK_CUSTOMER_NOT_FOUND`.

**E3. Editar webhook** ([09:33] Bruno)
- Método e rota: `PATCH /api/v1/webhooks/:id`
- Autenticação e role: JWT Bearer; qualquer role autenticada.
- Semântica: atualização parcial de `url`, `statuses` e `active` (H14); mesmas regras de validação de E1. A mudança de `statuses` vale para eventos inseridos depois dela, pois o filtro é aplicado na inserção ([09:34] Bruno).

Request:
```json
{ "statuses": ["PAID", "SHIPPED", "DELIVERED"], "active": true }
```
Response 200: mesmo formato de um item de E2.

Status: 200; 400 `VALIDATION_ERROR`; 401; 404 `WEBHOOK_NOT_FOUND` (inexistente ou removido).

**E4. Remover webhook** ([09:33] Bruno)
- Método e rota: `DELETE /api/v1/webhooks/:id`
- Autenticação e role: JWT Bearer; qualquer role autenticada.
- Semântica: exclusão lógica (H14); novos eventos deixam de ser gerados; eventos já na outbox vão para a DLQ quando o worker os pegar.

Request: sem body. Response 204: sem body.

Status: 204; 400 `VALIDATION_ERROR`; 401; 404 `WEBHOOK_NOT_FOUND`.

**E5. Rotacionar secret** ([09:21] Sofia)
- Método e rota: `POST /api/v1/webhooks/:id/rotate-secret` (H11)
- Autenticação e role: JWT Bearer; qualquer role autenticada.
- Semântica: gera nova secret; a anterior vale por mais 24h a partir desta chamada (H7). Uma segunda rotação dentro da janela substitui a anterior pela atual e reinicia a janela.

Request: sem body.

Response 200:
```json
{
  "id": "0b8e6d4a-5c2f-4f7e-8a1d-3e9c7b2a6f55",
  "secret": "1a3c5e7f9b2d4f6a8c0e2a4c6e8f0b2d4a6c8e0f2b4d6f8a0c2e4a6c8e0f2b4d",
  "previousSecretExpiresAt": "2026-12-09T13:00:00.000Z"
}
```
Status: 200; 400 `VALIDATION_ERROR`; 401; 404 `WEBHOOK_NOT_FOUND`.

**E6. Histórico de entregas** ([09:34] Marcos)
- Método e rota: `GET /api/v1/webhooks/:id/deliveries`
- Autenticação e role: JWT Bearer; qualquer role autenticada.
- Semântica: as 100 tentativas mais recentes do endpoint, da mais nova para a mais antiga (H15).

Request: sem body.

Response 200:
```json
{
  "data": [
    {
      "id": "c4d2e6f8-0a1b-4c3d-8e5f-7a9b1c3d5e7f",
      "eventId": "7d9e1f3a-5b7c-4d9e-8f1a-3b5c7d9e1f3a",
      "attempt": 1,
      "success": true,
      "httpStatus": 200,
      "durationMs": 184,
      "requestBody": "{\"event_id\":\"7d9e1f3a-5b7c-4d9e-8f1a-3b5c7d9e1f3a\",\"event_type\":\"order.status_changed\"}",
      "responseBody": "{\"received\":true}",
      "error": null,
      "createdAt": "2026-12-08T13:45:13.120Z"
    }
  ]
}
```
Status: 200; 400 `VALIDATION_ERROR`; 401; 404 `WEBHOOK_NOT_FOUND`.

**E7. Replay de evento da DLQ** ([09:18] Diego; [09:35] Diego)
- Método e rota: `POST /api/v1/admin/webhooks/dead-letter/:id/replay`
- Autenticação e role: JWT Bearer; role ADMIN via `requireRole('ADMIN')` ([09:36] Larissa).
- Semântica: recoloca o evento na outbox como pendente com o mesmo `eventId` (H5, H27); registra em log quem executou ([09:36] Sofia).

Request: sem body.

Response 200:
```json
{
  "deadLetterId": "e2f4a6b8-c0d2-4e4f-9a6b-8c0d2e4f6a8b",
  "eventId": "7d9e1f3a-5b7c-4d9e-8f1a-3b5c7d9e1f3a",
  "outboxStatus": "PENDING",
  "replayedAt": "2026-12-09T10:00:00.000Z",
  "replayedById": "a1b2c3d4-e5f6-4a7b-8c9d-0e1f2a3b4c5d"
}
```
Status: 200; 400 `VALIDATION_ERROR`; 401; 403 `FORBIDDEN` (role diferente de ADMIN); 404 `WEBHOOK_DEAD_LETTER_NOT_FOUND`; 409 `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED`.

**Efeito em endpoint existente.** `PATCH /api/v1/orders/:id/status` não ganha status novo: payload acima de 64KB não desfaz a mudança de status (H9). O corpo de sucesso não muda.

### 6.2 Contrato da chamada de webhook enviada ao cliente

`POST <url cadastrada>` com o corpo exatamente igual ao `payload` gravado na outbox.

| Header | Exemplo | Semântica | Origem |
|---|---|---|---|
| `Content-Type` | `application/json` | Corpo em JSON | [09:44] Diego |
| `X-Event-Id` | `7d9e1f3a-5b7c-4d9e-8f1a-3b5c7d9e1f3a` | UUID gerado na entrada do evento na outbox; igual em todas as tentativas e no replay; chave de deduplicação do cliente | [09:25] Diego; H5 |
| `X-Signature` | `sha256=5d41402abc4b2a76b9719d911017c592...` | HMAC-SHA256 do corpo com a secret do endpoint; durante as 24h após rotação, `sha256=<nova>,sha256=<antiga>` | [09:22] Sofia; H6; H7 |
| `X-Timestamp` | `2026-12-08T13:45:12.900Z` | Instante desta tentativa, para o cliente detectar replay attack se quiser | [09:44] Diego; H8 |
| `X-Webhook-Id` | `0b8e6d4a-5c2f-4f7e-8a1d-3e9c7b2a6f55` | Id do cadastro de webhook que gerou o envio | [09:44] Sofia |

Payload:
```json
{
  "event_id": "7d9e1f3a-5b7c-4d9e-8f1a-3b5c7d9e1f3a",
  "event_type": "order.status_changed",
  "timestamp": "2026-12-08T13:45:12.345Z",
  "order_id": "3c5e7a9b-1d3f-4a5c-9e7b-1d3f5a7c9e1b",
  "order_number": "ORD-000123",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "6f1c2a9e-1b7d-4c3e-9a51-2f0d8e7b4c10",
  "total_cents": 18500
}
```

| Campo | Semântica | Origem |
|---|---|---|
| `event_id` | Igual ao `X-Event-Id` | [09:43] Diego |
| `event_type` | Sempre `order.status_changed` nesta fase | [09:43] Diego; H29 |
| `timestamp` | Instante da mudança de status (inserção na outbox), ISO 8601 UTC | [09:43] Diego; H8 |
| `order_id` | `Order.id` | [09:43] Diego |
| `order_number` | `Order.orderNumber`, formato `ORD-000000` gerado por `reserveOrderNumber` | [09:43] Diego |
| `from_status`, `to_status` | Valores de `OrderStatus` da transição | [09:43] Diego |
| `customer_id` | `Order.customerId` | [09:43] Diego |
| `total_cents` | `Order.totalCents` no momento da mudança | [09:43] Diego; H29 |

Sem items; para detalhes o cliente consulta `GET /api/v1/orders/:id` ([09:43] Diego). Resposta esperada do cliente: qualquer 2xx em até 10s ([09:42] Diego; H19).

## 7. Erros, exceções e fallback

### 7.1 Matriz de erros

| Código | Status HTTP | Condição | Tratamento | Gerável com as classes existentes? | Situação |
|---|---|---|---|---|---|
| `WEBHOOK_NOT_FOUND` | 404 | Webhook inexistente ou com `deletedAt` em E3 a E6 | Service lança; `errorMiddleware` responde | Não: `NotFoundError` fixa `NOT_FOUND`. Nova subclasse `WebhookNotFoundError extends AppError` com `super(message, 404, 'WEBHOOK_NOT_FOUND')` | Citado em [09:28] Bruno |
| `WEBHOOK_INVALID_URL` | 400 | URL sem https | Pelo caminho decidido (Zod), a resposta é `VALIDATION_ERROR` com `details[].path = "url"` (H31) | Não pelo `validate`, que converte todo `ZodError` em `ValidationError` de código fixo. Se a revisão com Bruno e Diego mover a regra de esquema para o service, sai com `new BadRequestError(message, 'WEBHOOK_INVALID_URL')`, que já aceita código | Citado em [09:28] Bruno; não emitido nesta versão |
| `WEBHOOK_SECRET_REQUIRED` | n/a | Secret enviada pelo cliente | Não implementado: a secret é gerada pela plataforma ([09:31] Marcos) | n/a | Citado em [09:28] Bruno; sem condição de disparo |
| `WEBHOOK_CUSTOMER_NOT_FOUND` | 404 | `customerId` de E1 ou E2 não existe | Service lança | Não: nova subclasse `WebhookCustomerNotFoundError extends AppError` (404) | Proposto |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | n/a (interno) | Payload serializado acima de 65.536 bytes na inserção, ou no envio após replay (H9) | `publishWebhookEvent` grava o evento direto em `webhook_dead_letter` com este `failureReason`, na mesma transação, sem outbox e sem envio; a mudança de status não é desfeita; log de erro `webhook_payload_too_large`. No worker, move para a DLQ sem envio | Não usa `AppError`; string gravada em `failureReason`, não chega ao cliente HTTP | Proposto |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | Id de DLQ inexistente em E7 | Service lança | Não: nova subclasse `WebhookDeadLetterNotFoundError extends AppError` (404) | Proposto |
| `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` | 409 | Registro de DLQ com `replayedAt` preenchido (H27) | Service lança | Sim: `new ConflictError(message, 'WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED')` | Proposto |
| `WEBHOOK_DELIVERY_TIMEOUT` | n/a (interno do worker) | Sem resposta em 10s | Grava em `lastError` e `webhook_deliveries.error`; retry (4.3) | Não usa `AppError`; string gravada pelo worker, que não passa pelo `errorMiddleware` | Proposto |
| `WEBHOOK_DELIVERY_NETWORK_ERROR` | n/a (interno do worker) | DNS, conexão recusada, TLS inválido | Igual ao anterior | Igual ao anterior | Proposto |
| `WEBHOOK_DELIVERY_HTTP_ERROR` | n/a (interno do worker) | Resposta fora de 2xx (H19) | Igual ao anterior, com `httpStatus` gravado | Igual ao anterior | Proposto |
| `WEBHOOK_ENDPOINT_INACTIVE` | n/a (interno do worker) | Webhook inativo ou removido no momento do envio (H14) | Move direto para a DLQ com este `failureReason` | Igual ao anterior | Proposto |

Códigos existentes reaproveitados sem mudança e fora da matriz por não pertencerem ao módulo: `VALIDATION_ERROR`, `UNAUTHORIZED`, `FORBIDDEN`, `CONFLICT` (P2002) e `INTERNAL_SERVER_ERROR`. Falha de banco ao inserir na outbox chega como erro do Prisma; se não for P2002 nem P2025, o `errorMiddleware` responde 500 `INTERNAL_SERVER_ERROR` e a transação já foi desfeita ([ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)).

### 7.2 Estratégias de resiliência

| Estratégia | Definição | Origem |
|---|---|---|
| Timeout | 10s por chamada HTTP, via `AbortSignal.timeout(WEBHOOK_HTTP_TIMEOUT_MS)` | [09:42] Diego; H24; H34 |
| Retries | Envio original e mais 5 retries | [09:17] Larissa; H3 |
| Backoff | Tabela fixa 1m, 5m, 30m, 2h, 12h, sem jitter | [09:17] Diego |
| Fallback | DLQ em tabela separada e replay manual por ADMIN | [09:18] Diego; [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq-em-tabela-separada.md) |
| Isolamento | Envio em processo separado; a API não faz HTTP para clientes | [09:11] Diego; [ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md) |
| Recuperação de processamento interrompido | PROCESSING com `lockedAt` acima de 60s volta para PENDING | H18 |
| Falha de banco no worker | O ciclo registra `webhook_worker_cycle_failed` e tenta de novo no próximo ciclo, sem encerrar o processo | H18 |
| Encerramento | SIGINT e SIGTERM terminam o envio em curso e desconectam o Prisma | molde de `src/server.ts` |

**Não discutido na reunião e não implementado nesta fase:** circuit breaker por endpoint, jitter no backoff, tratamento diferente para 4xx e 5xx, `Retry-After`, bulkhead por cliente dentro do worker. **Em aberto:** rate limiting de saída (Q1). **Adiado:** aviso por email ao cliente ([09:37] Larissa). Nenhum desses itens é requisito deste FDD.

### 7.3 Invariantes

- I1. Se a transação de `changeStatus` faz commit e há webhook interessado, as linhas de outbox correspondentes existem, ou, para payload acima de 64KB, o registro em `webhook_dead_letter` (H9); se faz rollback, nenhuma dessas linhas existe ([09:06] Diego).
- I1a. O tamanho do payload nunca desfaz nem bloqueia uma mudança de status, e nenhum corpo acima de 65.536 bytes é enviado a cliente (H9; [09:04] Bruno).
- I2. Nenhuma chamada HTTP acontece dentro de `this.prisma.$transaction` de `changeStatus` ([09:04] Bruno).
- I3. `payload` de uma linha de outbox nunca é alterado após a inserção; todas as tentativas e o replay enviam os mesmos bytes ([09:52] Diego).
- I4. O `X-Event-Id` de um evento é o mesmo em todas as tentativas e no replay (H5).
- I5. `attempts` nunca passa de 6 numa linha de outbox (H3).
- I6. Um evento está em exatamente um destes estados: linha na outbox (PENDING, PROCESSING, FAILED ou DELIVERED) ou registro de DLQ ainda não reprocessado.
- I7. Toda URL gravada em `webhook_endpoints` começa com `https://` ([09:23] Sofia).
- I8. `secret` e `previousSecret` não aparecem em resposta de E2, E3, E6 nem em log (H20, H26).
- I9. Existe no máximo um processo worker em execução ([09:12] Diego).
- I10. Todo replay tem log com o id do usuário ADMIN ([09:36] Sofia).

## 8. Observabilidade

**O que já existe no código.**
- Logger Pino único (`src/shared/logger/index.ts`) com timestamp ISO, `base.service = 'order-management-api'` e redact de authorization, cookie, password, passwordHash, token e accessToken.
- `requestLogger` (`src/middlewares/request-logger.middleware.ts`) gera ou propaga `X-Request-Id` e registra `http_request` com `requestId`, `method`, `path`, `statusCode`, `durationMs` e `userId`.
- `errorMiddleware` registra erros não tratados com `requestId`.
- Não há métricas nem tracing distribuído; `package.json` não tem biblioteca para isso.

**Métricas (proposta, Hipótese H25).** Calculadas a partir dos logs abaixo ou por consulta SQL, sem biblioteca nova.

| Métrica | Fonte | Uso |
|---|---|---|
| `webhook_outbox_pending_count` | `COUNT(*)` por `status` em `webhook_outbox`, registrado em `webhook_worker_cycle` | Acúmulo de fila |
| `webhook_outbox_oldest_pending_age_ms` | `now - MIN(createdAt)` de PENDING elegível, no mesmo log | Atraso; alerta acima de 10s (H33) |
| `webhook_delivery_latency_ms` | `deliveredAt - createdAt` na primeira tentativa | Verificação da meta de 10s (H1) |
| `webhook_delivery_duration_ms` | `durationMs` de `webhook_deliveries` | Clientes lentos |
| `webhook_delivery_success_rate` | `success` por `webhookId` em `webhook_deliveries` | Saúde por cliente; insumo para Q1 |
| `webhook_retry_count` | Logs `webhook_delivery_failed` | Volume de retry |
| `webhook_dead_letter_count` | `COUNT(*)` de `webhook_dead_letter` sem `replayedAt` | Alerta em qualquer entrada nova (H33) |
| `webhook_worker_cycle_duration_ms` | Log `webhook_worker_cycle` | Capacidade do worker único |

**Logs (proposta, Hipótese H25 e H26).** Nomes em snake_case, como `server_started` e `http_request` já usados.

| Evento | Processo | Nível | Campos |
|---|---|---|---|
| `webhook_event_enqueued` | API | info | `eventId`, `webhookId`, `orderId`, `toStatus` |
| `webhook_payload_too_large` | API | error | `deadLetterId`, `eventId`, `webhookId`, `orderId`, `sizeBytes`, `limitBytes` (H9) |
| `webhook_config_changed` | API | info | `webhookId`, `customerId`, `action` (create, update, delete, rotate), `userId`, `requestId` |
| `webhook_dead_letter_replayed` | API | info | `deadLetterId`, `eventId`, `userId`, `requestId` (auditoria, [09:36] Sofia) |
| `webhook_worker_started` e `webhook_worker_stopped` | Worker | info | `pollIntervalMs`, `batchSize`, `signal` |
| `webhook_worker_cycle` | Worker | debug | `batchSize`, `processed`, `durationMs`, `pendingCount`, `oldestPendingAgeMs` |
| `webhook_delivery_succeeded` | Worker | info | `eventId`, `webhookId`, `orderId`, `attempt`, `httpStatus`, `durationMs` |
| `webhook_delivery_failed` | Worker | warn | `eventId`, `webhookId`, `attempt`, `errorCode`, `httpStatus`, `nextAttemptAt` |
| `webhook_event_dead_lettered` | Worker | error | `deadLetterId`, `eventId`, `webhookId`, `failureReason` |
| `webhook_worker_cycle_failed` | Worker | error | `err` |

Nenhum log contém `secret`, `previousSecret` ou o valor de `X-Signature` (H26). Os logs do worker usam `logger.child({ component: 'webhook-worker' })`, pois `base.service` continua `order-management-api` ([ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)).

**Tracing (proposta, Hipótese H25).** Sem OpenTelemetry nesta fase. A correlação ponta a ponta usa o `event_id`: aparece em `webhook_event_enqueued` (API), em todos os logs do worker, em `webhook_deliveries` e no header `X-Event-Id` recebido pelo cliente. O `requestId` da API não chega ao worker, porque a assinatura de `publishWebhookEvent` não o recebe ([09:41] Bruno); o elo entre a requisição de status e o evento é `orderId` mais o horário.

## 9. Dependências e compatibilidade

As versões de `package.json` são fixas; a coluna "Versão mínima" usa o valor fixado.

| Componente | Versão mínima | Observações |
|---|---|---|
| Node.js | 20 | `engines.node >= 20`; oferece `fetch`, `AbortSignal.timeout` e `crypto` nativos (H34) |
| TypeScript | 5.6.3 | `tsconfig.build.json` compila `src/**/*.ts`, incluindo `src/worker.ts` (novo) |
| tsx | 4.19.2 | Usado em `worker:dev` (H30) |
| express | 4.21.1 | Routers novos `/webhooks` e `/admin/webhooks` |
| @prisma/client e prisma | 5.22.0 | `$transaction` interativo e `Prisma.TransactionClient`; migration nova |
| MySQL | 8.0 | Imagem `mysql:8.0` em `docker-compose.yml`; sem serviço novo (R1) |
| zod | 3.23.8 | Schemas do módulo, incluindo a regra https |
| pino | 9.5.0 | `logger.child` no worker; redact ampliado |
| jsonwebtoken | 9.0.2 | Sem mudança; usado por `authenticate` |
| uuid | 11.0.3 | `v4` para o `event_id`, como em `request-logger.middleware.ts` |
| vitest | 2.1.4 | Testes novos; `fileParallelism: false` e `singleFork` mantidos |
| supertest | 7.0.0 | Testes HTTP dos endpoints E1 a E7 |

**Compatibilidade.**
- Nenhum contrato existente muda de formato nem ganha status novo. `PATCH /api/v1/orders/:id/status` passa a escrever na outbox e, para payload acima de 64KB, na DLQ (H9).
- A migration só cria tabelas e a relação inversa em `Customer`; não altera colunas existentes.
- Os testes atuais de `tests/orders.test.ts` continuam válidos sem webhooks cadastrados, pois `publishWebhookEvent` não insere nada nesse caso; `tests/setup.ts` precisa limpar as tabelas novas (seção 5.1).
- O deploy passa a ter dois processos: API e worker, com a mesma imagem e o mesmo `.env`.

## 10. Critérios de aceite técnicos

- [ ] C1. Migration aplicada cria `webhook_endpoints`, `webhook_outbox`, `webhook_dead_letter` e `webhook_deliveries` com os índices da seção 5.2, incluindo `status` e `createdAt` na outbox.
- [ ] C2. Teste de integração: `PATCH /api/v1/orders/:id/status` para um status assinado cria exatamente 1 linha de outbox por webhook interessado; forçando erro em `publishWebhookEvent`, `orders`, `order_status_history` e `webhook_outbox` ficam sem alteração (0 linhas novas).
- [ ] C3. Transição para status que nenhum webhook do customer assina cria 0 linhas de outbox.
- [ ] C4. Webhook inativo ou removido não recebe linha de outbox em mudanças posteriores.
- [ ] C5. Payload de 65.537 bytes ou mais: a mudança de status responde 200 e altera o pedido; 1 registro em `webhook_dead_letter` com `failureReason = WEBHOOK_PAYLOAD_TOO_LARGE`, 0 linhas na outbox, 0 chamadas ao cliente de teste e 1 log `webhook_payload_too_large` de nível error. Replay desse registro volta à DLQ com 0 chamadas ao cliente.
- [ ] C6. Com cliente de teste respondendo 200 em menos de 1s, 100% das 100 mudanças de status sequenciais com `deliveredAt - createdAt` abaixo de 10s; nenhuma coleta acima de 2s após o commit com o worker ocioso.
- [ ] C7. Cliente de teste que não responde: a chamada é abortada em 10s (tolerância de 1s) e o evento vai para FAILED com `WEBHOOK_DELIVERY_TIMEOUT`.
- [ ] C8. Teste unitário de `computeNextAttemptAt`: intervalos de 1m, 5m, 30m, 2h e 12h para `attempts` de 1 a 5 e `null` para 6.
- [ ] C9. Cliente sempre em 500: exatamente 6 linhas em `webhook_deliveries` para o evento, depois 1 registro em `webhook_dead_letter` e 0 linhas na outbox para aquele `eventId`.
- [ ] C10. Replay por ADMIN responde 200, cria linha PENDING com o mesmo `eventId` e gera log `webhook_dead_letter_replayed` com `userId`; por OPERATOR responde 403; segundo replay do mesmo registro responde 409; id inexistente responde 404 `WEBHOOK_DEAD_LETTER_NOT_FOUND`.
- [ ] C11. O cliente de teste valida `X-Signature` recalculando HMAC-SHA256 do corpo recebido com a secret devolvida em E1; após E5, durante 24h, ambas as secrets validam; após 24h, só a nova.
- [ ] C12. Todas as chamadas trazem `Content-Type`, `X-Event-Id`, `X-Signature`, `X-Timestamp` e `X-Webhook-Id`; `X-Event-Id` é igual ao `event_id` do corpo e igual entre tentativas.
- [ ] C13. E1 com URL `http://` responde 400 `VALIDATION_ERROR` com `details` apontando `url`.
- [ ] C14. E1 a E7 respondem com os status da seção 6.1, incluindo 401 sem token.
- [ ] C15. E2, E3 e E6 nunca devolvem `secret`; nenhum log produzido nos testes contém o valor da secret.
- [ ] C16. E6 devolve no máximo 100 itens, ordenados do mais recente para o mais antigo.
- [ ] C17. Matando o worker com evento em PROCESSING e reiniciando, o evento é reenviado em até 60s mais um ciclo.
- [ ] C18. `npm run worker` sobe o processo, registra `webhook_worker_started` e encerra com `webhook_worker_stopped` em SIGTERM sem erro.
- [ ] C19. `package.json` sem dependência nova e `docker-compose.yml` sem serviço novo.
- [ ] C20. `npm test` passa com os testes atuais e os novos.
- [ ] C21. Revisão de segurança da Sofia sobre HMAC e geração de secret concluída pelo menos 2 dias úteis antes do deploy ([09:46] Sofia).

## 11. Riscos e mitigação

**RK1. Carga extra na transação de `changeStatus`.**
- Probabilidade: média. Impacto: médio.
- Mitigação:
  - Consulta de webhooks por `customerId` indexado.
  - Inserção só quando há webhook interessado ([09:34] Bruno).
  - Medir `durationMs` de `http_request` em `PATCH /api/v1/orders/:id/status` antes e depois do deploy.
- Contingência: desativar webhooks problemáticos com E3 (`active: false`) enquanto se investiga; a transação volta ao custo anterior para aquele customer.

**RK2. Cliente lento ocupa o worker único e atrasa os demais.**
- Probabilidade: média. Impacto: alto (meta de 10s violada para todos).
- Mitigação:
  - Timeout de 10s ([09:42] Diego) e batch pequeno (H16).
  - Métricas `webhook_delivery_duration_ms` e `webhook_outbox_oldest_pending_age_ms` com alerta (H33).
- Contingência: desativar temporariamente o webhook do cliente lento com E3; levar à liderança a decisão sobre múltiplos workers, hoje adiada ([09:13] Diego).

**RK3. Worker parado sem ninguém perceber.**
- Probabilidade: média. Impacto: alto (eventos acumulam na outbox).
- Mitigação:
  - Alerta por ausência de `webhook_worker_cycle` por 30s (H33).
  - Política de reinício automático do processo no ambiente de execução.
- Contingência: reiniciar o worker; os eventos ficam na outbox e são entregues na retomada, sem perda (I1).

**RK4. Secret exposta em log ou resposta.**
- Probabilidade: média. Impacto: alto.
- Mitigação:
  - `redactPaths` com `*.secret` e `*.previousSecret` (H26).
  - Respostas de E2, E3 e E6 sem secret (I8) e critério C15.
  - Revisão da Sofia ([09:46] Sofia).
- Contingência: rotação imediata por E5; a janela de 24h permite que o cliente migre ([09:21] Sofia).

**RK5. Qualquer usuário autenticado gerencia webhooks de qualquer customer.**
- Probabilidade: alta. Impacto: alto (redirecionamento de eventos de outro cliente).
- Mitigação:
  - Log `webhook_config_changed` com `userId` em toda alteração.
  - Levar Q2 para decisão antes do deploy; o endurecimento de roles está adiado ([09:37] Sofia) e não faz parte deste FDD.
- Contingência: auditoria pelos logs e restauração da URL anterior via E3, com rotação de secret por E5.

**RK6. Duplicatas processadas pelo cliente.**
- Probabilidade: média. Impacto: médio.
- Mitigação:
  - `X-Event-Id` estável (I4).
  - Documentação destacada no portal ([09:26] Marcos).
- Contingência: suporte ao cliente com o histórico de E6, que mostra cada tentativa por `eventId`.

**RK7. Evento entregue fora de ordem após retry.**
- Probabilidade: baixa. Impacto: médio.
- Mitigação:
  - Payload com `timestamp`, `from_status` e `to_status` para o cliente descartar evento antigo (H2).
  - Limitação documentada no portal junto com a semântica at-least-once.
- Contingência: o cliente consulta `GET /api/v1/orders/:id` para obter o status atual ([09:43] Diego).

**RK8. Crescimento contínuo de `webhook_outbox` e `webhook_deliveries`.**
- Probabilidade: alta. Impacto: médio no longo prazo.
- Mitigação:
  - Índice `[status, nextAttemptAt]` para que o ciclo não leia linhas entregues.
  - Acompanhar o tamanho das tabelas; arquivamento está fora do escopo ([09:08] Diego).
- Contingência: propor a feature de arquivamento como item próprio quando o volume afetar o ciclo.

**RK9. URL cadastrada aponta para rede interna da plataforma (não discutido na reunião).**
- Probabilidade: baixa. Impacto: alto.
- Mitigação:
  - Incluir o ponto na revisão de segurança da Sofia ([09:46] Sofia).
- Contingência: desativar o webhook por E3 e investigar pelos logs `webhook_config_changed`.

**RK10. Prazo e revisão de segurança.**
- Probabilidade: média. Impacto: alto (risco comercial com a Atlas, [09:00] Marcos).
- Mitigação:
  - Agendar a revisão da Sofia com 2 dias úteis de antecedência ([09:46] Sofia).
  - Fechar Q3 com a Atlas ([09:47] Marcos).
- Contingência: entregar primeiro outbox, worker e E1, mantendo a revisão de segurança antes de qualquer deploy.

**RK11. Hipóteses deste FDD rejeitadas na revisão com Bruno e Diego ([09:50] Larissa).**
- Probabilidade: média. Impacto: médio.
- Mitigação:
  - Hipóteses numeradas (H1 a H34) para revisão item a item.
  - Revisar H3, H5, H6 e H7 antes de codar, porque afetam contrato público e modelo de dados, e H9, porque define que evento acima de 64KB vai à DLQ sem envio.
- Contingência: ajustar o FDD e a migration antes da primeira entrega.

**RK12. Evento acima de 64KB fica na DLQ e o cliente não é notificado (H9).**
- Probabilidade: baixa ("Nenhum evento nosso vai chegar perto disso", [09:24] Diego). Impacto: médio (cliente sem aviso daquela mudança).
- Mitigação:
  - Log `webhook_payload_too_large` de nível error e alerta em qualquer entrada nova na DLQ (H33).
  - Critério C5 cobre o caminho sem envio e sem rollback.
- Contingência: investigar a origem do payload grande (indica erro, [09:23] Sofia); o cliente obtém o estado atual por `GET /api/v1/orders/:id` ([09:43] Diego).
