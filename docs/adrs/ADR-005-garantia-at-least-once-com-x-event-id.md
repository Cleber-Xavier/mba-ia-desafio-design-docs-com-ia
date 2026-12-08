# ADR-005: Garantia de entrega at-least-once com X-Event-Id
**Status:** Aceito
**Data:** 2026-12-07
**Origem da decisão:** reunião técnica de quinta-feira (data não registrada na transcrição)
**ADRs relacionados:** ADR-001, ADR-002, ADR-003, ADR-007

## Contexto e Problema
Com outbox, worker e retry (ADR-001 a ADR-003), há situações em que a plataforma não sabe se o cliente processou um envio, por exemplo quando a resposta não chega dentro do timeout e o evento volta para retry ([09:42] Diego). É preciso definir qual garantia de entrega a plataforma oferece e como o cliente lida com repetições.

## Fatores de Decisão
- Não perder eventos.
- Complexidade compatível com um time pequeno.
- Seguir o padrão de mercado de webhooks, que os clientes já conhecem.
- Dar ao cliente um meio simples de identificar repetições.

## Alternativas Consideradas
1. At-least-once, com identificador único por evento no header `X-Event-Id` para deduplicação do lado do cliente (escolhida).
2. Exactly-once.
3. At-most-once, sem reenvio (não discutida na reunião).

## Decisão
A plataforma garante entrega at-least-once: o mesmo evento pode chegar mais de uma vez e o cliente precisa estar preparado. Cada evento recebe um UUID gerado no momento em que entra na outbox, único por evento, enviado no header `X-Event-Id`. O cliente deduplica pelo identificador do lado dele ([09:25] Diego). A semântica será comunicada com destaque no portal de desenvolvedor ([09:26] Marcos).

## Prós e Contras das Alternativas
**At-least-once com X-Event-Id (escolhida)**
- Pró: nenhum evento é perdido por incerteza de entrega; modelo simples; usado por Stripe e GitHub, segundo [09:25] Diego.
- Contra: transfere ao cliente a responsabilidade de deduplicar ([09:25] Sofia).

**Exactly-once**
- Pró: o cliente não precisa tratar duplicatas.
- Contra: exige coordenação dos dois lados e fica muito mais complexo ([09:25] Diego). Descartado.

**At-most-once (não discutida na reunião)**
- Pró: sem duplicatas e sem retry.
- Contra: qualquer falha de rede ou indisponibilidade do cliente perde o evento, o que contraria a política de retry do ADR-003.

## Consequências
### Positivas
- Retry e replay da DLQ podem reenviar sem risco de perda; a plataforma não precisa saber se o cliente já processou.
- Identificador estável por evento facilita a rastreabilidade entre plataforma e cliente.
- Segue o padrão de geração de UUID já usado no projeto (ids dos modelos em `prisma/schema.prisma` e request id em `src/middlewares/request-logger.middleware.ts`).

### Negativas
- Trade-off: ganha-se simplicidade e nenhuma perda de evento, paga-se com duplicatas possíveis e com trabalho de deduplicação em cada cliente.
- Um cliente que ignore o `X-Event-Id` pode processar o mesmo evento duas vezes; a correção depende da documentação no portal e da disciplina do cliente.
- Ponto em aberto: não foi discutido se o replay manual da DLQ (ADR-003) mantém o mesmo `X-Event-Id` do evento original ou gera um novo. A deduplicação no cliente depende dessa resposta.
- Ponto em aberto: com retry, um evento em backoff pode ser entregue depois de um evento posterior do mesmo pedido; a reunião não tratou esse caso.

## Referências
- [09:24] Diego; [09:25] Diego; [09:25] Sofia; [09:26] Marcos; [09:26] Larissa; [09:42] Diego; [09:48] Larissa
- `prisma/schema.prisma`
- `src/middlewares/request-logger.middleware.ts`
- `package.json` (dependência `uuid`)
