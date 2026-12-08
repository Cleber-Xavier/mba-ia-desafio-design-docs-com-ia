# ADR-003: Política de retry com backoff exponencial e DLQ em tabela separada
**Status:** Aceito
**Data:** 2026-12-07
**Origem da decisão:** reunião técnica de quinta-feira (data não registrada na transcrição)
**ADRs relacionados:** ADR-001, ADR-002, ADR-005, ADR-006

## Contexto e Problema
O worker (ADR-002) vai encontrar clientes fora do ar, lentos ou com erro. É preciso definir quantas vezes reenviar, com que intervalo, e o que fazer com eventos que nunca conseguem ser entregues. Já houve cliente com indisponibilidade de duas horas em manutenção planejada ([09:16] Diego). Um evento não pode ficar pendurado para sempre se o cliente sumir ([09:15] Diego).

## Fatores de Decisão
- Cobrir indisponibilidades reais de algumas horas sem descartar o evento.
- Ter um fim definido para cada evento (falha permanente).
- Manter a leitura da outbox principal limpa e preservar evidência para debug e reprocessamento.
- Reprocessamento controlado, restrito a quem administra a plataforma.

## Alternativas Consideradas
1. Retry com backoff exponencial em 5 tentativas (1m, 5m, 30m, 2h, 12h), seguido de falha permanente e DLQ na tabela separada `webhook_dead_letter` (escolhida).
2. Retry indefinido com backoff, sem DLQ.
3. DLQ representada como status "failed" na própria outbox.

## Decisão
Falhas de envio são retentadas com backoff exponencial, em 5 tentativas com progressão 1m, 5m, 30m, 2h e 12h, o que soma quase 15 horas entre a primeira falha e a última tentativa ([09:17] Diego). Esgotadas as tentativas, o evento é considerado falha permanente e movido para a tabela `webhook_dead_letter`, com o payload, o motivo da falha e o timestamp.

O reprocessamento é manual, por um endpoint administrativo que recoloca o evento na outbox como pendente. Esse endpoint exige role ADMIN do JWT, reaproveitando o `requireRole` existente, e registra em log quem executou o replay, para auditoria ([09:36] Sofia; [09:36] Larissa).

O número de tentativas foi debatido como parâmetro desta alternativa: 3 tentativas foram propostas ([09:16] Bruno) e recusadas porque a janela de cerca de 30 minutos não cobre indisponibilidades de 2h ([09:16] Diego).

## Prós e Contras das Alternativas
**5 tentativas com backoff e DLQ separada (escolhida)**
- Pró: janela de quase 15h cobre indisponibilidades já vistas; todo evento termina entregue ou na DLQ; a outbox fica só com o que está em andamento.
- Contra: duas tabelas para manter; eventos na DLQ dependem de ação manual.

**Retry indefinido com backoff**
- Pró: nenhum evento é abandonado automaticamente.
- Contra: evento fica pendurado para sempre se o cliente sumir ([09:15] Diego). Descartado.

**DLQ como status "failed" na outbox**
- Pró: uma tabela a menos.
- Contra: mistura eventos mortos com a fila ativa; a tabela separada deixa a leitura da outbox mais limpa e serve de evidência para debug e reprocessamento ([09:18] Diego). Descartada.

## Consequências
### Positivas
- Indisponibilidades de algumas horas do cliente não causam perda de evento.
- Fim previsível para cada evento; nada fica retentando indefinidamente.
- A DLQ concentra os casos que exigem investigação, com motivo da falha registrado.
- Replay restrito a ADMIN e auditado em log.

### Negativas
- Trade-off: ganha-se resiliência a quedas longas e uma outbox enxuta, paga-se com entregas que podem chegar quase 15h atrasadas e com eventos que exigem intervenção manual quando caem na DLQ.
- Um cliente fora do ar por mais tempo que a janela perde as notificações até que um ADMIN faça replay; o aviso ao cliente sobre falhas não faz parte desta fase ([09:37] Larissa).
- Reenvios aumentam a chance de entregas duplicadas, o que depende da garantia definida no ADR-005.
- Ponto em aberto: "5 tentativas" com 5 intervalos admite duas leituras, 5 tentativas no total incluindo o envio original, ou envio original mais 5 retries.
- Ponto em aberto: o status "falhou" citado para a outbox em [09:08] Diego não foi revisto depois da escolha da DLQ separada; seu papel ao lado da DLQ não foi definido.

## Referências
- [09:08] Diego; [09:15] Diego; [09:16] Bruno; [09:16] Diego; [09:16] Larissa; [09:17] Diego; [09:17] Marcos; [09:17] Larissa; [09:18] Diego; [09:19] Larissa; [09:35] Larissa; [09:36] Sofia; [09:36] Larissa; [09:37] Larissa; [09:48] Larissa
- `src/middlewares/auth.middleware.ts` (`requireRole`)
- `src/modules/users/user.routes.ts` (uso existente de `requireRole` com ADMIN)
- `src/shared/logger/index.ts`
