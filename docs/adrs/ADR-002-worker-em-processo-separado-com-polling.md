# ADR-002: Worker em processo separado, lendo a outbox por polling
**Status:** Aceito
**Data:** 2026-12-07
**Origem da decisão:** reunião técnica de quinta-feira (data não registrada na transcrição)
**ADRs relacionados:** ADR-001, ADR-003, ADR-005

## Contexto e Problema
Com o padrão outbox (ADR-001), os eventos ficam gravados em `webhook_outbox` e alguém precisa lê-los e fazer as chamadas HTTP aos clientes. É preciso decidir como esse leitor descobre que há eventos novos e onde ele roda.

O MySQL não tem listener nativo equivalente ao NOTIFY/LISTEN do Postgres, e triggers só executam SQL, sem notificar processo externo ([09:09] Diego). Os clientes consideram "tempo real" qualquer coisa abaixo de 10 segundos ([09:02] Marcos).

## Fatores de Decisão
- Atender a latência abaixo de 10 segundos (RNF-01).
- Não depender de recurso que o MySQL não oferece (RES-03).
- O envio não pode parar quando a API reinicia.
- Mesma stack e mesmo banco, sem infraestrutura nova (RES-02); PrismaClient é por processo (RES-04).

## Alternativas Consideradas
1. Worker em processo separado da API, lendo a outbox por polling a cada 2 segundos (escolhida).
2. Trigger do banco para tornar o worker reativo.
3. Worker rodando dentro da mesma instância da API.

## Decisão
O worker roda como processo Node separado da API, com entry-point própria no mesmo molde de `src/server.ts` e script npm dedicado, usando a mesma stack e o mesmo banco, com instância própria de PrismaClient apontando para a mesma `DATABASE_URL`. Ele lê a outbox por polling em loop a cada 2 segundos, buscando os eventos pendentes mais antigos em batch, processando e atualizando o status de cada evento.

Nesta fase roda um único worker. A ordem de entrega é garantida apenas por `order_id` e enquanto houver um só worker; não há garantia de ordering global, o que fica documentado como limitação conhecida ([09:13] Larissa).

## Prós e Contras das Alternativas
**Processo separado com polling de 2s (escolhida)**
- Pró: funciona com o MySQL como ele é; sobrevive a reinícios da API; reaproveita stack e banco.
- Contra: consultas periódicas ao banco mesmo sem eventos; até 2s de atraso adicional por ciclo; um processo a mais para operar.

**Trigger do banco para worker reativo**
- Pró: reação imediata à inserção ([09:09] Bruno).
- Contra: a trigger não notifica processo externo; avisar o worker exigiria improviso como escrever em arquivo ou chamar um endpoint ([09:09] Diego). Descartada.

**Worker dentro da instância da API**
- Pró: nenhum processo novo para implantar.
- Contra: se a API reinicia, o worker para junto ([09:11] Diego). Descartada.

## Consequências
### Positivas
- Envio de webhooks isolado do ciclo de vida da API.
- Polling de 2s cabe com folga na meta de 10 segundos, segundo [09:09] Diego, e o atraso foi aceito por produto ([09:10] Marcos).
- Nenhuma dependência nova: mesmo banco, mesmo ORM, mesma linguagem.

### Negativas
- Trade-off: ganha-se simplicidade e independência da API, paga-se com carga constante de consultas na outbox e latência adicional de até um ciclo de polling.
- Mais um processo para implantar, monitorar e reiniciar; hoje `package.json` só tem scripts para a API.
- Com um único worker, a vazão de envio é limitada a esse processo. Se houver mais de um worker em paralelo, a garantia de ordem por `order_id` se perde ([09:12] Diego).
- Divergência entre reunião e código: em [09:09] Diego disse "Trigger no banco a gente até tem", mas a migration existente não cria nenhuma trigger.
- Hipótese: "latência mínima vai ser 2 segundos no pior caso" ([09:10] Larissa) foi lida como atraso máximo de 2s introduzido pelo polling, e não como latência total de ponta a ponta.
- Ponto em aberto: se a meta de 10 segundos vale da mudança de status até o cliente receber, até a primeira tentativa, ou também para entregas com retry.
- Ponto em aberto: com retry, um evento em backoff pode ser ultrapassado por um evento posterior do mesmo pedido; a reunião não tratou esse caso.
- Ponto em aberto: tamanho do batch ("batch pequeno") não foi quantificado.

## Referências
- [09:02] Marcos; [09:08] Diego; [09:09] Diego; [09:09] Bruno; [09:10] Marcos; [09:10] Larissa; [09:11] Diego; [09:11] Larissa; [09:11] Bruno; [09:12] Diego; [09:13] Larissa; [09:14] Marcos; [09:30] Bruno
- `src/server.ts`
- `src/config/database.ts` (`createPrismaClient`)
- `package.json`
- `prisma/migrations/20260519182739_init/migration.sql`
