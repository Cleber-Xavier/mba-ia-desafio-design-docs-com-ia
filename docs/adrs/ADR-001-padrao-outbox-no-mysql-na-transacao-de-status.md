# ADR-001: Padrão Outbox no MySQL, na mesma transação da mudança de status
**Status:** Aceito
**Data:** 2026-12-07
**Origem da decisão:** reunião técnica de quinta-feira (data não registrada na transcrição)
**ADRs relacionados:** ADR-002, ADR-003, ADR-005, ADR-007, ADR-008

## Contexto e Problema
Três clientes B2B querem ser notificados quando o status de um pedido deles muda, em vez de fazer polling em GET /orders. A notificação precisa nascer da mudança de status, que hoje acontece no método `changeStatus` do `OrderService`, dentro de uma transação que atualiza `orders` e grava em `order_status_history` (e mexe em estoque em algumas transições).

O problema é registrar o evento de notificação de forma confiável: nunca pode haver mudança de status sem evento, nem evento de uma mudança que sofreu rollback. Ao mesmo tempo, a chamada HTTP ao cliente não pode entrar nessa transação, porque um cliente lento travaria outras mudanças e um cliente fora do ar não pode provocar rollback.

## Fatores de Decisão
- Atomicidade entre mudança de status e registro do evento (RNF-06).
- A transação de mudança de status não pode depender de chamada HTTP (RES-07).
- Time pequeno: não subir infraestrutura nova, usar o MySQL existente (RES-02).
- Latência de notificação abaixo de 10 segundos (RNF-01).

## Alternativas Consideradas
1. Disparo síncrono da chamada HTTP dentro do service de orders.
2. Fila externa com Redis Streams (ou Redis Cluster).
3. Padrão outbox: tabela `webhook_outbox` no MySQL existente, com inserção na mesma transação da mudança de status (escolhida).

## Decisão
Adotar o padrão outbox no MySQL existente. Quando o status de um pedido muda, o evento é inserido na tabela `webhook_outbox` dentro da mesma transação SQL que atualiza `orders` e `order_status_history`. Commit e rollback valem para os dois: se a inserção na outbox falhar, a mudança de status é desfeita. O envio HTTP fica fora da transação, a cargo de um worker separado (ADR-002).

## Prós e Contras das Alternativas
**Disparo síncrono**
- Pró: simples, sem tabela nem processo novo.
- Contra: acrescenta HTTP a uma transação já pesada; cliente lento trava mudanças de status de outros pedidos; cliente fora do ar obrigaria a escolher entre rollback do status ou perda do evento ([09:04] Bruno). Descartado ([09:06] Diego).

**Redis Streams / Redis Cluster**
- Pró: mecanismo próprio para fila de eventos.
- Contra: exige subir e operar infraestrutura nova; considerado overengineering para um time pequeno ([09:07] Larissa; [09:07] Diego). Também não resolve sozinho a atomicidade com a transação do MySQL.

**Outbox no MySQL (escolhida)**
- Pró: atomicidade garantida pelo próprio banco; nenhuma infraestrutura nova; o evento fica persistido e auditável.
- Contra: mais uma escrita numa transação já pesada; a tabela cresce e precisa de índices e manutenção.

## Consequências
### Positivas
- Não existe status alterado sem evento registrado, nem evento de mudança desfeita ([09:06] Diego; [09:41] Diego).
- A disponibilidade dos clientes deixa de afetar a mudança de status: falhas de envio ficam isoladas no worker.
- Nenhum componente de infraestrutura novo para operar; reaproveita o MySQL e o Prisma já usados.

### Negativas
- Trade-off: ganha-se consistência e simplicidade operacional, paga-se com mais carga na transação de `changeStatus` e com entrega assíncrona (a notificação depende do ciclo de leitura do worker, ADR-002).
- A tabela `webhook_outbox` cresce continuamente. Índices em status e `created_at` e leitura apenas de pendentes foram citados para conter o custo ([09:08] Diego); o arquivamento de linhas entregues ficou fora do escopo desta feature.
- Uma falha ao inserir na outbox passa a impedir a mudança de status do pedido.
- Divergência entre reunião e código: em [09:04] Bruno a transação foi descrita como sempre decrementando `stock_quantity`. No código, o débito de estoque só ocorre na transição PENDING para PAID e há reposição no cancelamento a partir de PAID ou PROCESSING (`shouldDebitStock` e `shouldReplenishStock` em `src/modules/orders/order.status.ts`). O peso da transação varia conforme a transição.

## Referências
- [09:03] Larissa; [09:04] Bruno; [09:06] Diego; [09:07] Larissa; [09:07] Diego; [09:08] Diego; [09:08] Larissa; [09:40] Bruno; [09:41] Diego; [09:48] Larissa; [09:49] Diego
- `src/modules/orders/order.service.ts` (`OrderService.changeStatus`, transação interativa via `$transaction`)
- `src/modules/orders/order.status.ts`
- `prisma/schema.prisma` (datasource MySQL, modelos `Order` e `OrderStatusHistory`)
- `src/config/database.ts`
