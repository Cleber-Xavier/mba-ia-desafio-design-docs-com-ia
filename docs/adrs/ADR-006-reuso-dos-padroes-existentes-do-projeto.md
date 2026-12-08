# ADR-006: Reuso dos padrões existentes do projeto
**Status:** Aceito
**Data:** 2026-12-07
**Origem da decisão:** reunião técnica de quinta-feira (data não registrada na transcrição)
**ADRs relacionados:** ADR-002, ADR-003, ADR-008

## Contexto e Problema
A feature de webhooks traz um módulo de configuração, tabelas novas, um worker e novos erros. O projeto já tem padrões estabelecidos de estrutura, erros, log, validação, autorização e identificadores. É preciso decidir se a feature segue esses padrões ou introduz soluções próprias. Os participantes descreveram os padrões existentes durante a reunião; esta decisão foi conferida contra o código.

## Fatores de Decisão
- Time pequeno e prazo curto (três sprints).
- Consistência com o restante da base de código.
- Não introduzir bibliotecas novas para algo que já existe (RES-06).
- Os novos erros devem ser tratados pelo middleware central sem alterá-lo ([09:29] Bruno).

## Alternativas Consideradas
1. Reuso máximo dos padrões existentes (escolhida).
2. Id auto incremental na tabela de outbox, fora do padrão UUID.
3. Worker reutilizando o mesmo PrismaClient da API.

## Decisão
A feature segue os padrões do projeto ([09:30] Larissa):
- Novo módulo `webhooks` em `src/modules/`, com controller, service, repository, routes e schemas, como os demais domínios ([09:27] Bruno).
- Erros como subclasses de `AppError`, no molde de `InsufficientStockError` e `InvalidStatusTransitionError`, com códigos de prefixo `WEBHOOK_` ([09:28] Bruno; [09:29] Larissa).
- Logger Pino único do projeto (`logger` / `createLogger`), sem logger novo.
- `errorMiddleware` centralizado para os erros HTTP do módulo.
- Validação com schemas Zod pelo middleware `validate`.
- Replay da DLQ protegido pelo `requireRole` existente com role ADMIN (ADR-003).
- Ids em UUID, como os demais modelos ([09:51] Larissa).
- Worker com instância própria de PrismaClient, mesma `DATABASE_URL` ([09:30] Bruno).

## Prós e Contras das Alternativas
**Reuso máximo (escolhida)**
- Pró: menos código novo; o time já conhece os padrões; respostas de erro e logs uniformes.
- Contra: a feature herda as limitações atuais desses padrões (ver Consequências Negativas).

**Id auto incremental na outbox**
- Pró: id compacto e naturalmente ordenado.
- Contra: foge do padrão do projeto, que usa UUID ([09:51] Diego; [09:51] Larissa). Descartado.

**Mesmo PrismaClient da API no worker**
- Pró: um único pool de conexão.
- Contra: inviável, pois PrismaClient é por processo e o worker é outro processo Node ([09:29] Diego; [09:30] Bruno). Descartado.

## Consequências
### Positivas
- Padrões confirmados no código: `AppError` com `statusCode`, `errorCode` e `details`; `InsufficientStockError` com `INSUFFICIENT_STOCK` e `InvalidStatusTransitionError` com `INVALID_STATUS_TRANSITION`; `errorMiddleware` trata `AppError`, `ZodError` e erros conhecidos do Prisma; `validate` padroniza falhas de schema Zod como `ValidationError`, no mesmo formato de resposta dos demais erros (com a limitação de código descrita em Consequências Negativas); `requireRole` já é usado com ADMIN; `createPrismaClient` permite instância por processo.
- Novos erros com prefixo `WEBHOOK_` chegam ao cliente HTTP no mesmo formato dos demais.
- Nenhuma biblioteca nova.

### Negativas
- Trade-off: ganha-se velocidade e consistência, paga-se herdando as lacunas dos padrões atuais, listadas abaixo como divergências entre reunião e código.
- Divergência: `NotFoundError` fixa o código `NOT_FOUND` e não aceita código customizado. Um `WEBHOOK_NOT_FOUND` não sai dessa classe como ela está; `BadRequestError`, `ConflictError` e `UnprocessableEntityError` aceitam código próprio.
- Divergência: a recusa de URL http foi decidida como validação no schema Zod ([09:23] Sofia), mas `validate` (`src/middlewares/validate.middleware.ts`) converte todo `ZodError` em `ValidationError`, cujo código é fixo `VALIDATION_ERROR` (`src/shared/errors/http-errors.ts`). Assim, essa recusa não sai como `WEBHOOK_INVALID_URL`, código citado em [09:28] Bruno.
- Divergência: o middleware de erro trata do Prisma apenas P2002 (conflito) e P2025 (não encontrado); os demais erros do Prisma viram 500, e não "trata Prisma" de forma geral como dito em [09:29] Bruno.
- Divergência: `errorMiddleware` atua só no ciclo de requisição HTTP do Express. Falhas do worker não passam por ele, então "pega nossos erros sem mudar nada" vale para o CRUD e o replay, não para o processamento da outbox.
- Divergência: o padrão de módulo não é uniforme. `auth` não tem repository e `orders` tem um arquivo extra (`order.status.ts`).
- Divergência: "Tudo é uuid" ([09:51] Larissa) vale para as entidades, mas `OrderNumberSequence` usa id inteiro.
- Divergência: o logger tem `base.service` fixo como `order-management-api`; logs do worker sairão com o mesmo identificador da API.
- Divergência: "usuários que representam o cliente" ([09:32] Marcos) não aparece no código. `User` não tem vínculo com `Customer` e as roles são só ADMIN e OPERATOR.
- Ponto em aberto: a lista completa de códigos `WEBHOOK_` não foi fechada, e `WEBHOOK_SECRET_REQUIRED` ([09:28] Bruno) sugere secret enviada pelo cliente, o que conflita com secret gerada pela plataforma ([09:31] Marcos).

## Referências
- [09:23] Sofia; [09:27] Bruno; [09:28] Bruno; [09:29] Larissa; [09:29] Bruno; [09:29] Diego; [09:30] Bruno; [09:30] Larissa; [09:31] Marcos; [09:32] Marcos; [09:36] Larissa; [09:51] Diego; [09:51] Larissa
- `src/shared/errors/http-errors.ts` (subclasses de `AppError`)
- `src/middlewares/error.middleware.ts` (`errorMiddleware`)
- `src/shared/logger/index.ts` (`createLogger`, `logger`)
- `src/middlewares/validate.middleware.ts` (`validate`)
- `prisma/schema.prisma` (ids UUID, `UserRole`, `OrderNumberSequence`)
