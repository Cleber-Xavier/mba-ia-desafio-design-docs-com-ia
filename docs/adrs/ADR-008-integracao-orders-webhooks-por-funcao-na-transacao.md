# ADR-008: Integração entre orders e webhooks por função que recebe a transação corrente
**Status:** Aceito
**Data:** 2026-12-07
**Origem da decisão:** reunião técnica de quinta-feira (data não registrada na transcrição)
**ADRs relacionados:** ADR-001, ADR-006, ADR-007

## Contexto e Problema
O ADR-001 exige que a inserção na outbox aconteça na mesma transação de `changeStatus`, que pertence ao módulo de orders. A outbox pertence ao novo módulo de webhooks. É preciso decidir como o módulo de orders aciona o de webhooks sem quebrar a atomicidade e sem acoplar mais do que o necessário ([09:40] Bruno).

## Fatores de Decisão
- A inserção do evento precisa usar a mesma transação da mudança de status.
- Menor acoplamento possível entre os módulos de orders e webhooks.
- Mudança pequena no `OrderService`, que é o ponto crítico da integração.

## Alternativas Consideradas
1. Função `publishWebhookEvent` do módulo de webhooks que recebe o cliente da transação atual, o pedido e os status de origem e destino, chamada pelo `order.service` (escolhida).
2. Injetar o repository do webhook inteiro no `OrderService`.

## Decisão
O `order.service` chama, dentro da transação de `changeStatus`, a função `publishWebhookEvent`, que recebe o cliente da transação corrente junto com o pedido e a transição. O `OrderService` não recebe o repository de webhooks como dependência ([09:41] Bruno; [09:41] Diego).

Hipótese: a decisão foi considerada fechada pela aprovação de [09:41] Diego e pela continuidade sem objeção em [09:42] Larissa. Ela não consta do resumo final de [09:48] Larissa.

## Prós e Contras das Alternativas
**Função recebendo a transação (escolhida)**
- Pró: o módulo de orders conhece um único ponto de entrada do módulo de webhooks; a atomicidade vem de usar a transação recebida; segue o estilo já usado em `OrderService`, cujos métodos privados de estoque recebem o cliente da transação.
- Contra: a assinatura da função expõe o tipo de transação do Prisma, prendendo a integração ao ORM.

**Injetar o repository inteiro no OrderService**
- Pró: segue a injeção por construtor usada na montagem dos serviços em `src/app.ts`.
- Contra: expõe ao `OrderService` todo o repository de webhooks quando ele só precisa registrar um evento ([09:41] Diego). Descartado.

## Consequências
### Positivas
- Atomicidade preservada sem que orders conheça detalhes da outbox.
- Superfície de integração pequena e fácil de localizar no código de `changeStatus`.
- A construção do `OrderService` em `buildControllers` não muda de dependências.

### Negativas
- Trade-off: ganha-se baixo acoplamento e atomicidade, paga-se com uma dependência direta de orders para webhooks e com o vínculo da função ao tipo de transação do Prisma.
- Toda mudança de status passa a depender do módulo de webhooks e da tabela de outbox; testes de orders passam a envolver essa tabela.
- O filtro por status desejado é aplicado na inserção (RF-06), então a transação de status também passa a consultar a configuração de webhooks do customer.

## Referências
- [09:40] Bruno; [09:41] Bruno; [09:41] Diego; [09:42] Larissa; [09:48] Larissa
- `src/modules/orders/order.service.ts` (`OrderService`, `changeStatus`, `debitStock`, `replenishStock`)
- `src/app.ts` (`buildControllers`)
