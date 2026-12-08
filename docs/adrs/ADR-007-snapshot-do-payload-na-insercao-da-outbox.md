# ADR-007: Snapshot do payload do evento na inserção da outbox
**Status:** Aceito
**Data:** 2026-12-07
**Origem da decisão:** reunião técnica de quinta-feira (data não registrada na transcrição)
**ADRs relacionados:** ADR-001, ADR-003, ADR-005

## Contexto e Problema
Entre a gravação do evento na outbox (ADR-001) e o envio, pode haver segundos ou, com retry, horas (ADR-003). Nesse intervalo o pedido pode mudar. É preciso decidir se o evento guarda o conteúdo pronto no momento da mudança de status ou só uma referência ao pedido, montando o conteúdo na hora de enviar.

A decisão foi tomada no fim da reunião, depois da saída de Marcos e Sofia, com Larissa, Diego e Bruno.

## Fatores de Decisão
- O evento deve refletir o estado do pedido no momento da mudança de status.
- Reenvios do mesmo evento devem ser coerentes entre si.
- O payload é enxuto, sem items ([09:43] Diego), então guardar o conteúdo completo tem custo limitado.

## Alternativas Consideradas
1. Gravar o payload já renderizado (snapshot) no momento da inserção na outbox (escolhida).
2. Gravar só o `order_id` e renderizar o payload no momento do envio.

## Decisão
O payload do evento é renderizado e gravado na outbox no momento da inserção, dentro da transação da mudança de status. O worker envia esse conteúdo gravado, sem consultar o pedido novamente ([09:52] Larissa; [09:52] Diego; [09:52] Bruno).

## Prós e Contras das Alternativas
**Snapshot na inserção (escolhida)**
- Pró: o evento reflete o estado de quando o status mudou ([09:52] Larissa); todo reenvio do mesmo evento tem o mesmo conteúdo; o worker não depende de ler pedidos.
- Contra: mais dados por linha na outbox; o conteúdo é montado dentro da transação de mudança de status.

**Só order_id, renderização no envio**
- Pró: linhas menores na outbox; transação de status um pouco mais leve.
- Contra: se o pedido mudar depois, o evento deixa de refletir a mudança que o gerou, criando "caso esquisito" ([09:52] Larissa). Descartado.

## Consequências
### Positivas
- Coerência entre o evento e a transição que o originou, mesmo com retries de horas.
- Retries e replay da DLQ reenviam o mesmo conteúdo, o que combina com a deduplicação por `X-Event-Id` (ADR-005).
- O worker fica independente do modelo de pedidos para montar a mensagem.

### Negativas
- Trade-off: ganha-se fidelidade histórica e reenvios consistentes, paga-se com mais armazenamento por evento e com o custo de montar o payload dentro de uma transação já pesada.
- O cliente não recebe dados atualizados do pedido no reenvio; para o estado atual ele consulta GET /orders/:id ([09:43] Diego).
- Eventos já gravados mantêm o formato de payload da época em que foram inseridos.
- A decisão foi tomada só por três participantes, sem Marcos (produto) e Sofia (segurança).
- Ponto em aberto: o timestamp ISO 8601 do payload e o `X-Timestamp` podem ser o mesmo horário de envio ou o do payload ser o horário da mudança de status; a reunião não definiu.
- Ponto em aberto: o limite de 64KB gera erro, mas não foi definido se o erro ocorre na inserção da outbox ou no envio.

## Referências
- [09:43] Diego; [09:51] Bruno; [09:52] Larissa; [09:52] Diego; [09:52] Bruno
- `src/modules/orders/order.service.ts` (`OrderService.changeStatus`)
- `prisma/schema.prisma` (modelo `Order`)
