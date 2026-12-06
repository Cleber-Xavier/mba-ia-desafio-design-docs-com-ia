# Inventário da Reunião: Sistema de Webhooks de Notificação de Pedidos

Versão 2: correções da revisão humana aplicadas

Fonte única: TRANSCRICAO.md (reunião técnica, quinta-feira, 09:00 a 09:53).
Participantes: Larissa (Tech Lead), Marcos (PM), Bruno (Eng. Pleno, Pedidos), Diego (Eng. Sênior, Plataforma, entrou às 09:05), Sofia (Eng. Segurança, saiu às 09:50).

---

## 1. Itens por categoria

### DECISAO

| ID | Resumo (1 linha) | Origem |
|---|---|---|
| DEC-01 | Padrão outbox no MySQL existente: evento inserido em `webhook_outbox` na mesma transação SQL da mudança de status (commit e rollback juntos) | [09:06] Diego; [09:07] Diego; [09:08] Larissa; [09:40] Bruno; [09:41] Diego; [09:48] Larissa |
| DEC-02 | Worker lê a outbox por polling em loop a cada 2 segundos (ver RNF-02) | [09:09] Diego; [09:10] Marcos; [09:10] Larissa |
| DEC-03 | Worker roda como processo separado da API, com entry-point nova `src/worker.ts` e script `npm run worker`, mesmo banco e mesma stack | [09:11] Diego; [09:11] Larissa; [09:11] Bruno; [09:11] Diego; [09:12] Larissa; [09:28] Bruno; [09:28] Diego |
| DEC-04 | Nesta fase, single-worker; ordering garantido só por order_id, sem ordering global, documentado como limitação conhecida (também RESTRICAO) | [09:12] Diego; [09:13] Larissa; [09:14] Marcos |
| DEC-05 | Retry com backoff exponencial: 5 tentativas, progressão 1m/5m/30m/2h/12h, depois falha permanente e DLQ | [09:15] Diego; [09:15] Bruno; [09:16] Larissa; [09:17] Diego; [09:17] Marcos; [09:17] Larissa |
| DEC-06 | DLQ em tabela separada `webhook_dead_letter` com payload, motivo da falha e timestamp | [09:18] Diego; [09:18] Bruno; [09:48] Larissa |
| DEC-07 | Assinatura HMAC-SHA256 sobre o corpo do request no header `X-Signature`, secret única por endpoint, rotação com grace period de 24h (rotação também em RF-07) | [09:20] Sofia; [09:21] Sofia; [09:22] Sofia; [09:48] Larissa |
| DEC-08 | Garantia de entrega at-least-once; `X-Event-Id` (UUID gerado na entrada da outbox) para deduplicação do lado do cliente | [09:24] Diego; [09:25] Diego; [09:26] Larissa |
| DEC-09 | Reuso máximo do existente: módulo `src/modules/webhooks` (controller, service, repository, routes, schemas), AppError, Pino, middleware de erro, schemas Zod | [09:27] Bruno; [09:28] Diego; [09:29] Bruno; [09:30] Larissa |
| DEC-10 | Códigos de erro do módulo com prefixo `WEBHOOK_` (ex.: WEBHOOK_NOT_FOUND, WEBHOOK_INVALID_URL), seguindo o padrão AppError | [09:28] Bruno; [09:29] Larissa; [09:48] Larissa |
| DEC-11 | Endpoint de replay de DLQ exige role ADMIN do JWT, reaproveitando o `requireRole` existente | [09:35] Larissa; [09:36] Sofia; [09:36] Larissa |
| DEC-12 | Id da outbox em UUID, seguindo o padrão do projeto | [09:51] Diego; [09:51] Larissa |
| DEC-13 | Payload do evento gravado já renderizado (snapshot) no momento da inserção na outbox | [09:51] Bruno; [09:52] Larissa; [09:52] Diego; [09:52] Bruno |
| DEC-14 | Integração no order.service via função pura `publishWebhookEvent(tx, order, fromStatus, toStatus)` que recebe o tx da transação atual, sem injetar o repository inteiro | [09:41] Bruno; [09:41] Diego; [09:42] Larissa |

### RF

| ID | Resumo (1 linha) | Origem |
|---|---|---|
| RF-01 | Notificar clientes B2B (Atlas Comercial, MaxDistribuição, Nova Cargo) quando o status de um pedido deles muda, substituindo polling em GET /orders | [09:00] Marcos; [09:02] Marcos; [09:03] Sofia |
| RF-02 | Cadastro de webhook via POST com url e lista de status desejados; secret gerada pela plataforma e devolvida na criação | [09:31] Marcos |
| RF-03 | Configuração de webhook armazena url, secret, customer_id e estado ativo | [09:21] Bruno; [09:21] Sofia |
| RF-04 | customer_id informado no body ou no path da requisição, não extraído do JWT | [09:32] Larissa; [09:33] Bruno |
| RF-05 | Endpoints PATCH (editar), DELETE (remover) e GET (listar webhooks de um customer) | [09:33] Bruno |
| RF-06 | Filtro de eventos por endpoint (lista de status), aplicado na inserção da outbox; se nenhum webhook do customer quer o status, não insere | [09:33] Bruno; [09:33] Marcos; [09:34] Diego; [09:34] Bruno; [09:34] Diego |
| RF-07 | Endpoint para o cliente pedir nova secret (rotação); a antiga continua válida por 24h em paralelo (ver DEC-07) | [09:21] Sofia; [09:22] Sofia |
| RF-08 | GET /webhooks/:id/deliveries com histórico das últimas 100 entregas: sucesso/falha, payload, response, tempo de resposta | [09:34] Marcos; [09:35] Larissa |
| RF-09 | Replay manual de DLQ via POST /admin/webhooks/dead-letter/:id/replay, recolocando o evento na outbox como pendente | [09:18] Diego; [09:19] Larissa; [09:35] Diego |
| RF-10 | Endpoint de replay registra em log quem executou a ação, para auditoria | [09:36] Sofia |
| RF-11 | Payload JSON com event_id, event_type (ex.: "order.status_changed"), timestamp ISO 8601, order_id, order_number, from_status, to_status, customer_id e campos básicos da order (ex.: total_cents), sem items | [09:43] Marcos; [09:43] Diego; [09:44] Bruno |
| RF-12 | Headers do envio: X-Event-Id, X-Signature, X-Timestamp, Content-Type application/json e X-Webhook-Id | [09:44] Marcos; [09:44] Diego; [09:44] Sofia; [09:45] Diego |
| RF-13 | CRUD de configuração de webhook acessível a qualquer role autenticada nesta fase (também próximo de DECISAO, consta no resumo) | [09:36] Marcos; [09:37] Sofia; [09:48] Larissa |
| RF-14 | Worker busca eventos pendentes mais antigos em batch, processa e atualiza o status do evento (pendente, processando, falhou, entregue) | [09:08] Diego; [09:09] Diego |

### RNF

| ID | Resumo (1 linha) | Origem |
|---|---|---|
| RNF-01 | Latência de notificação abaixo de 10 segundos ("tempo real" para os clientes) | [09:02] Marcos; [09:09] Diego |
| RNF-02 | Latência adicional de até 2s devido ao polling aceita (ver DEC-02) | [09:10] Marcos; [09:10] Larissa |
| RNF-03 | Timeout de 10s na chamada HTTP do worker; sem resposta é tratado como falha e vai para retry | [09:42] Sofia; [09:42] Diego |
| RNF-04 | Limite de 64KB por payload; acima disso gera erro (não trunca) | [09:23] Sofia; [09:24] Diego; [09:24] Larissa |
| RNF-05 | TLS obrigatório: URL do webhook deve ser https; http é recusado por validação no schema Zod | [09:23] Sofia |
| RNF-06 | Atomicidade: se a inserção na outbox falhar, a mudança de status sofre rollback; nunca status mudar sem evento (ver DEC-01) | [09:40] Bruno; [09:41] Diego |
| RNF-07 | Desempenho da outbox: índices em status e created_at; leitura apenas de pendentes em batch pequeno | [09:07] Bruno; [09:08] Diego |
| RNF-08 | Janela total de retry de quase 15h entre primeira falha e última tentativa considerada aceitável | [09:17] Diego; [09:17] Marcos |
| RNF-09 | Prazo: Atlas quer até fim de novembro; estimativa de três sprints com revisão de segurança incluída no fim | [09:00] Marcos; [09:45] Marcos; [09:46] Larissa; [09:47] Larissa; [09:48] Larissa |
| RNF-10 | Revisão de segurança da Sofia (HMAC e geração de secret) com pelo menos dois dias úteis antes do deploy | [09:46] Sofia; [09:47] Larissa; [09:49] Sofia |

### RESTRICAO

| ID | Resumo (1 linha) | Origem |
|---|---|---|
| RES-01 | Escopo apenas outbound: clientes recebem webhooks, não enviam | [09:02] Sofia; [09:02] Marcos; [09:03] Sofia |
| RES-02 | Time pequeno: não subir infraestrutura nova, usar o MySQL existente | [09:07] Larissa; [09:07] Diego |
| RES-03 | MySQL não tem listener nativo (NOTIFY/LISTEN); triggers só executam SQL e não notificam processo externo | [09:09] Diego |
| RES-04 | PrismaClient é por processo: worker usa instância própria, mesma DATABASE_URL e mesmo banco | [09:11] Bruno; [09:29] Diego; [09:30] Bruno |
| RES-05 | JWT atual é do usuário operador; clientes usam a API com usuários que os representam | [09:32] Bruno; [09:32] Marcos |
| RES-06 | Não introduzir logger novo (Pino já em todo o projeto); middleware de erro deve tratar os novos erros sem mudança (ver DEC-09) | [09:29] Bruno |
| RES-07 | A transação de mudança de status já é pesada (orders, order_status_history, stock_quantity) e não pode depender de chamada HTTP | [09:04] Bruno |

### DESCARTADO

| ID | Resumo (1 linha) | Origem |
|---|---|---|
| DESC-01 | Disparo síncrono no service de orders. Motivo: transação já pesada, cliente lento travaria outras mudanças, cliente fora do ar não pode causar rollback | [09:03] Larissa; [09:04] Bruno; [09:04] Larissa; [09:06] Diego |
| DESC-02 | Redis Streams / Redis Cluster. Motivo: exigiria subir mais infra, overengineering para time pequeno | [09:07] Larissa; [09:07] Diego |
| DESC-03 | Trigger do banco para worker reativo. Motivo: MySQL não notifica processo externo, exigiria improviso; polling de 2s já atende | [09:09] Bruno; [09:09] Diego |
| DESC-04 | Retry indefinido com backoff. Motivo: evento ficaria pendurado para sempre se o cliente sumir | [09:15] Diego |
| DESC-05 | 3 tentativas de retry. Motivo: janela curta (cerca de 30 min) não cobre indisponibilidades já vistas de 2h | [09:16] Bruno; [09:16] Diego; [09:16] Larissa |
| DESC-06 | DLQ como status "failed" na própria outbox. Motivo: tabela separada deixa a leitura da outbox mais limpa e serve de evidência para debug e reprocessamento | [09:17] Larissa; [09:18] Diego |
| DESC-07 | Secret global da plataforma. Motivo: se uma vaza, vaza tudo | [09:21] Sofia |
| DESC-08 | Truncar payload acima do limite. Motivo: payload desse tamanho indica erro, preferível falhar | [09:23] Sofia; [09:24] Larissa |
| DESC-09 | Garantia exactly-once. Motivo: exigiria coordenação dos dois lados, muito mais complexo | [09:25] Diego |
| DESC-10 | customer_id implícito do JWT. Motivo: o JWT atual é do usuário operador, não do cliente | [09:31] Marcos; [09:32] Bruno; [09:32] Larissa |
| DESC-11 | Filtrar eventos na hora do envio. Motivo: filtrar na inserção evita criar linhas desnecessárias | [09:34] Diego; [09:34] Bruno |
| DESC-12 | Worker reutilizar o mesmo PrismaClient da API. Motivo: PrismaClient é por processo | [09:29] Diego; [09:30] Bruno |
| DESC-13 | Id auto incremental na outbox. Motivo: o padrão do projeto é UUID | [09:51] Diego; [09:51] Larissa |
| DESC-14 | Guardar só order_id e renderizar o payload no envio. Motivo: o pedido pode mudar depois e o evento deixaria de refletir o estado da mudança | [09:51] Bruno; [09:52] Larissa |
| DESC-15 | Worker rodando dentro da instância da API. Motivo: se a API reinicia, perde o worker | [09:11] Diego; [09:11] Diego |
| DESC-16 | Injetar o repository inteiro do webhook no OrderService. Motivo: basta uma função pura recebendo o tx, não precisa injetar o repository inteiro | [09:41] Bruno; [09:41] Diego |
| DESC-17 | Enviar os items do pedido no payload. Motivo: não inflar o payload; se o cliente quiser detalhes, consulta GET /orders/:id depois | [09:43] Diego; [09:44] Bruno |

### ADIADO

| ID | Resumo (1 linha) | Origem |
|---|---|---|
| ADI-01 | Aviso por email ao cliente quando o webhook dele falha (ex.: 3 falhas seguidas); próxima fase, após medir impacto | [09:37] Marcos; [09:37] Larissa; [09:38] Marcos; [09:48] Larissa |
| ADI-02 | Dashboard visual para o cliente ver seus webhooks; "agora não", painel é projeto separado do time de frontend | [09:39] Marcos; [09:40] Larissa; [09:48] Larissa |
| ADI-03 | Escalar para múltiplos workers (particionar por order_id ou lock pessimista) | [09:12] Diego; [09:13] Bruno; [09:13] Diego |
| ADI-04 | Arquivamento de linhas entregues da outbox após cerca de 30 dias, fora do escopo da feature | [09:08] Diego |
| ADI-05 | Endurecer as roles exigidas no CRUD de configuração de webhook | [09:36] Marcos; [09:37] Sofia |

### EM_ABERTO

| ID | Resumo (1 linha) | Origem |
|---|---|---|
| ABE-01 | Rate limiting de envio por cliente: observar e decidir depois | [09:38] Diego; [09:39] Larissa; [09:39] Diego; [09:39] Larissa; [09:48] Larissa |
| ABE-02 | Nome do arquivo de processamento do worker: `webhook.worker.ts` ou `webhook.processor.ts` | [09:28] Bruno |
| ABE-03 | customer_id vai no body ou no path: as duas opções foram citadas, nenhuma escolhida | [09:32] Larissa |
| ABE-04 | Lista completa de códigos de erro do módulo (citados alguns exemplos seguidos de "etc.") | [09:28] Bruno |

---

## 2. Falas corrigidas ou contraditórias

| # | Fala original | Correção ou mudança | Versão que vale |
|---|---|---|---|
| 1 | [09:03] Larissa: disparar "sincronamente" ou "algum tipo de fila/outbox" | [09:06] Diego: "Síncrono está fora de questão... eu nem chamaria de 'fila', o que a gente quer aqui é um padrão outbox" | Padrão outbox (DEC-01) |
| 2 | [09:31] Marcos: "Customer_id implícito do JWT" | [09:32] Bruno: JWT é do operador; [09:32] Larissa: "customer_id é passado no body ou no path. Não vem do JWT" | customer_id no body ou path (RF-04), forma exata em aberto (ABE-03) |
| 3 | [09:15] Diego sugere 5 tentativas; [09:16] Bruno: "3 não é melhor?" | [09:16] Diego: "3 é pouco"; [09:16] Larissa: "Cinco fica bom"; [09:17] Larissa: "Decidido" | 5 tentativas (DEC-05) |
| 4 | [09:15] Diego: cinco tentativas cobrem "uma janela de até 12 ou 24 horas" | [09:17] Diego: progressão 1m/5m/30m/2h/12h, "total de quase 15 horas" | Progressão 1m/5m/30m/2h/12h, quase 15h (DEC-05, RNF-08) |
| 5 | [09:00] Marcos: Atlas quer entrega "até fim do trimestre" | [09:45] Marcos: "A Atlas quer pra fim de novembro" | Fim de novembro (mais recente), a confirmar com a Atlas ([09:47] Marcos) |
| 6 | [09:08] Diego: status da outbox inclui "falhou" | [09:17] Larissa pergunta se DLQ é "failed" na própria outbox; [09:18] Diego opta por tabela separada | DLQ em tabela separada (DEC-06); papel do status "falhou" na outbox não foi revisto |
| 7 | [09:28] Bruno cita código de erro `WEBHOOK_SECRET_REQUIRED` (sugere secret enviada pelo cliente) | [09:31] Marcos: "secret é gerada pela gente e devolvida na criação" | Secret gerada pela plataforma (RF-02); o código de erro citado não foi revisto |
| 8 | [09:22] Sofia: HMAC "sobre o corpo do request" | [09:48] Larissa: HMAC "sobre payload" | Sem correção explícita; ver Ambiguidades |

---

## 3. Ambiguidades

| # | Termo ou número | Leituras possíveis | Origem |
|---|---|---|---|
| 1 | "abaixo de 10 segundos" | (a) da mudança de status até o cliente receber; (b) até a primeira tentativa de envio; (c) vale só para entregas sem falha, ou também com retry | [09:02] Marcos |
| 2 | "A latência mínima vai ser 2 segundos no pior caso" | (a) atraso máximo do polling é 2s; (b) atraso mínimo é 2s; (c) latência total de ponta a ponta, somando processamento e HTTP (timeout de até 10s) | [09:10] Larissa |
| 3 | "5 tentativas" com progressão de 5 intervalos | (a) 5 tentativas no total, incluindo a primeira; (b) 1 envio original mais 5 retries (6 no total, o que casa com 5 intervalos) | [09:15] Diego; [09:17] Diego; [09:17] Larissa; [09:48] Larissa |
| 4 | "64KB" | (a) 64.000 bytes ou 65.536 bytes; (b) só o corpo JSON ou corpo mais headers; (c) "erro" na inserção da outbox, no envio, ou envio direto para DLQ | [09:24] Diego; [09:24] Larissa |
| 5 | "últimos 100 webhooks que vocês mandaram pra mim" em GET /webhooks/:id/deliveries | (a) 100 por endpoint (pelo :id); (b) 100 por customer ("pra mim"); (c) cada tentativa de retry conta como uma entrega ou só o evento; (d) limite fixo ou paginação | [09:34] Marcos |
| 6 | "timestamp ISO 8601" no payload vs `X-Timestamp` "timestamp do envio" | (a) os dois são o horário do envio; (b) o do payload é o horário da mudança de status (snapshot) e o do header é o da tentativa | [09:43] Diego; [09:44] Diego |
| 7 | "status" | (a) status do pedido (PAID, SHIPPED...); (b) status do evento na outbox (pendente, processando, falhou, entregue); (c) "lista de status" do filtro como status de destino (to_status) ou qualquer transição | [09:08] Diego; [09:31] Marcos; [09:33] Marcos |
| 8 | event_type "tipo order.status_changed" | (a) único tipo de evento da fase; (b) exemplo de um conjunto maior de tipos | [09:43] Diego |
| 9 | "campos básicos da order tipo total_cents" | (a) apenas total_cents além dos citados; (b) lista maior ainda não definida | [09:43] Diego |
| 10 | HMAC "sobre o corpo do request" vs "sobre payload" | (a) mesmo conteúdo (corpo serializado); (b) payload antes da serialização; (c) se X-Timestamp entra ou não na assinatura | [09:22] Sofia; [09:48] Larissa |
| 11 | "a antiga fica válida por 24 horas" | (a) 24h a partir do pedido de rotação; (b) 24h após o primeiro uso da nova secret; (c) se o envio assina com as duas ou só com a nova durante a janela | [09:21] Sofia |
| 12 | "ordering implícita por order_id" com single-worker | (a) ordem garantida sempre que houver um só worker; (b) com retry, um evento em backoff pode ser ultrapassado por um posterior do mesmo pedido | [09:12] Diego; [09:13] Larissa |
| 13 | "batch pequeno" e "30 dias ou assim" | Valores não quantificados; tamanho do batch e prazo de arquivamento podem ter várias leituras | [09:08] Diego |
| 14 | "estado ativo" | (a) flag que suspende envios; (b) exclusão lógica; comportamento com webhook inativo não definido | [09:21] Bruno |
| 15 | "fim do trimestre" / "fim de novembro" / "três sprints" | Duração da sprint não informada; não ficou dito se três sprints cabem até fim de novembro | [09:00] Marcos; [09:45] Marcos; [09:46] Larissa |
| 16 | "qualquer role autenticada" | (a) inclui operador e usuários que representam o cliente; (b) qualquer usuário pode gerenciar webhooks de qualquer customer, já que customer_id vem no body ou path | [09:36] Marcos; [09:37] Sofia |
| 17 | "falhou 3 vezes seguidas" (ADI-01) | (a) 3 eventos seguidos que foram para DLQ; (b) 3 tentativas falhas de um mesmo evento | [09:37] Marcos |

---

## 4. Menções ao código existente

| Item citado | Tipo | Origem |
|---|---|---|
| GET /orders e GET /orders/:id | Endpoints existentes | [09:00] Marcos; [09:43] Diego |
| Tabela `orders` | Tabela | [09:04] Bruno; [09:06] Diego |
| Tabela `order_status_history` | Tabela | [09:04] Bruno; [09:06] Diego |
| `stock_quantity` dos produtos | Campo/tabela de produtos | [09:04] Bruno |
| Service de orders, método `changeStatus`, OrderService / order.service | Service e método | [09:03] Larissa; [09:40] Bruno; [09:41] Bruno |
| MySQL existente | Banco de dados | [09:07] Diego; [09:09] Diego |
| Triggers de banco existentes ("Trigger no banco a gente até tem") | Recurso de banco | [09:09] Diego |
| `src/server.ts` | Entry-point da API | [09:11] Larissa |
| Prisma client / PrismaClient e pool de conexão | ORM | [09:11] Bruno; [09:29] Diego; [09:30] Bruno |
| `DATABASE_URL` | Variável de ambiente | [09:30] Bruno |
| Padrão `src/modules` com controller, service, repository, routes e schemas | Padrão de estrutura | [09:27] Bruno |
| `AppError`, `InsufficientStockError`, `InvalidStatusTransitionError` | Classes de erro | [09:28] Bruno |
| Códigos `INSUFFICIENT_STOCK`, `INVALID_STATUS_TRANSITION` | Padrão de códigos de erro | [09:28] Bruno |
| Logger Pino | Biblioteca | [09:29] Bruno |
| Middleware de erro centralizado (trata AppError, Zod e Prisma) | Middleware | [09:29] Bruno; [09:30] Larissa |
| Schemas Zod | Validação | [09:23] Sofia; [09:30] Larissa |
| JWT do usuário operador; usuários que representam o cliente | Autenticação | [09:32] Bruno; [09:32] Marcos |
| Role ADMIN e `requireRole` | Autorização | [09:35] Larissa; [09:36] Larissa |
| Padrão de ids UUID no projeto | Convenção | [09:51] Larissa |
| Status de pedido PAID, PROCESSING, SHIPPED, DELIVERED | Enum de status | [09:12] Larissa; [09:33] Marcos |
| Campos `order_number`, `total_cents` da order | Campos | [09:43] Diego |

Artefatos novos citados (não existem ainda, listados para rastreabilidade): `webhook_outbox` [09:06] Diego; `webhook_dead_letter` [09:18] Diego; `src/worker.ts` e `npm run worker` [09:11] Larissa; `src/modules/webhooks` [09:27] Bruno; `webhook.worker.ts` / `webhook.processor.ts` [09:28] Bruno; `publishWebhookEvent` [09:41] Bruno; POST /admin/webhooks/dead-letter/:id/replay [09:18] Diego; GET /webhooks/:id/deliveries [09:34] Marcos.

---

## 5. Dependências organizacionais

Ações de pessoas ou áreas fora do sistema, das quais a entrega depende.

| ID | Resumo (1 linha) | Origem |
|---|---|---|
| DEP-01 | PM documenta no portal de desenvolvedor, com destaque, a semântica at-least-once/dedup por X-Event-Id e a integração via API | [09:26] Marcos; [09:40] Marcos |

---

## 6. Contexto do processo

| ID | Resumo (1 linha) | Origem |
|---|---|---|
| CTX-01 | Status do documento técnico: Larissa vai abrir o doc de design da feature e marcar sessão de revisão com Bruno e Diego (revisores) antes de começar a codar | [09:50] Larissa |

---

## 7. Autoverificação

### 7.1 Segunda leitura da transcrição
Reli a transcrição de [09:00] a [09:53]. Itens incluídos ou ajustados nesta segunda leitura:
- RF-10 (log de auditoria do replay, [09:36] Sofia), que não aparece no resumo final da Larissa.
- RES-03 (MySQL sem LISTEN/NOTIFY, [09:09] Diego) e RES-07 (transação já pesada, [09:04] Bruno).
- RNF-07 (índices e batch, [09:08] Diego) e RF-14 (ciclo de status do evento).
- DESC-11 (filtrar no envio), DESC-12 (mesmo PrismaClient) e DESC-15 (worker na instância da API).
- ADI-04 (arquivamento de 30 dias) e ADI-05 (endurecer roles do CRUD).
- Contradições 6 e 7 da seção 2 (status "falhou" vs DLQ separada, WEBHOOK_SECRET_REQUIRED vs secret gerada).
- Ambiguidades 6, 12, 16 e 17 da seção 3.

Falas deliberadamente não classificadas por serem ações administrativas e não informação de requisito: [09:47] Marcos (confirmar prazo com a Atlas), [09:49] Marcos (atualizar clientes). A fala [09:50] Larissa (doc de design e revisão com Bruno e Diego) passou a ser registrada em CTX-01. Falas de cortesia e entrada/saída ([09:00] Larissa, [09:05], [09:50], [09:53]) também ficaram de fora.

### 7.2 Conferência de [hh:mm] Nome
Conferi cada origem contra a transcrição. Pontos verificados com atenção: Diego só fala a partir de [09:05]; Sofia não fala após [09:49]; as falas de [09:51] e [09:52] (UUID e snapshot) têm apenas Larissa, Diego e Bruno; [09:36] tem falas de Sofia, Larissa e Marcos; [09:42] tem Sofia (pergunta e "Bom.") e Diego (10 segundos). Não encontrei origem com falante ou horário inexistente.

### 7.3 DESCARTADO e ADIADO versus DECISAO e RF
- Síncrono (DESC-01) não aparece como decisão; a decisão é outbox (DEC-01).
- Redis (DESC-02), trigger (DESC-03), retry indefinido (DESC-04), 3 tentativas (DESC-05), DLQ na outbox (DESC-06), secret global (DESC-07), truncar (DESC-08), exactly-once (DESC-09), customer_id do JWT (DESC-10), filtro no envio (DESC-11), mesmo PrismaClient (DESC-12), auto incremento (DESC-13), renderizar no envio (DESC-14), worker na API (DESC-15), injetar repository inteiro (DESC-16) e items no payload (DESC-17): nenhum aparece em DECISAO ou RF. DESC-16 é o oposto de DEC-14 e DESC-17 é coerente com RF-11 ("sem items").
- Email (ADI-01), dashboard (ADI-02), múltiplos workers (ADI-03), arquivamento (ADI-04) e endurecimento de roles (ADI-05) não aparecem em DECISAO ou RF. RF-13 registra o estado atual (qualquer role autenticada), e ADI-05 a mudança futura; não há sobreposição.

### 7.4 Fala que fecha cada DECISAO
| ID | Fala de fechamento |
|---|---|
| DEC-01 | [09:08] Larissa: "Tá decidido então: outbox em MySQL." (reforçado em [09:48] Larissa e confirmado em [09:49] Diego, Bruno, Sofia, Marcos) |
| DEC-02 | [09:10] Larissa: "Vamos registrar isso como uma decisão. Worker em polling, 2s." |
| DEC-03 | [09:12] Larissa: "Anotado." e resumo [09:48] Larissa "Worker separado", confirmado em [09:49] |
| DEC-04 | [09:13] Larissa: "Documentamos como limitação conhecida." |
| DEC-05 | [09:17] Larissa: "Decidido: 5 tentativas, backoff 1m/5m/30m/2h/12h." |
| DEC-06 | Resumo [09:48] Larissa "DLQ persistida em tabela separada", confirmado em [09:49] |
| DEC-07 | [09:22] Sofia: "Decidido: HMAC-SHA256 sobre o corpo do request, secret por endpoint..." e resumo [09:48], confirmado em [09:49] |
| DEC-08 | [09:26] Larissa: "At-least-once com X-Event-Id pra dedup do lado do cliente. Decisão." |
| DEC-09 | [09:30] Larissa: "Decisão: reuso máximo do que já existe." |
| DEC-10 | [09:29] Larissa: "Prefixo WEBHOOK_ pra tudo do módulo." e resumo [09:48], confirmado em [09:49] |
| DEC-11 | [09:36] Larissa: "Decidido, role ADMIN obrigatório no replay..." |
| DEC-12 | [09:51] Larissa: "UUID, segue o padrão do resto do projeto." e [09:51] Diego: "Beleza" |
| DEC-13 | [09:52] Bruno: "Beleza, snapshot. Decidido." após [09:52] Larissa e [09:52] Diego concordarem |
| DEC-14 | [09:41] Diego: "Boa, função pura recebendo o tx. Não precisa injetar repository inteiro."; [09:42] Larissa segue a reunião sem objeção ("Tá fluindo bem.") |

### 7.5 Quantidade de itens por categoria
| Categoria | Quantidade |
|---|---|
| DECISAO | 14 |
| RF | 14 |
| RNF | 10 |
| RESTRICAO | 7 |
| DESCARTADO | 17 |
| ADIADO | 5 |
| EM_ABERTO | 4 |
| Total das categorias | 71 |
| Dependências organizacionais (seção 5) | 1 |
| Contexto do processo (seção 6) | 1 |

### 7.6 Correções da revisão humana (versão 2)
| # | Correção | Status |
|---|---|---|
| 1 | ABE-02 (publishWebhookEvent) reclassificado como DECISAO | Aplicada: virou DEC-14, origem [09:41] Bruno; [09:41] Diego; [09:42] Larissa. EM_ABERTO renumerado (ABE-03, ABE-04, ABE-05 viraram ABE-02, ABE-03, ABE-04) |
| 2 | DESCARTADO "injetar o repository inteiro do webhook no OrderService" | Aplicada: DESC-16, motivo de [09:41] Diego |
| 3 | RF-14 (portal do desenvolvedor) movido para nova seção "Dependências organizacionais" | Aplicada: virou DEP-01 na seção 5; RF-15 renumerado para RF-14 |
| 4 | DESCARTADO "enviar os items do pedido no payload" | Aplicada: DESC-17, motivo de [09:43] Diego |
| 5 | [09:50] Larissa registrada na nova seção "Contexto do processo" | Aplicada: CTX-01 na seção 6 |
| 6 | Remover a contradição 8 ("uma hora de reunião") | Aplicada: removida; a antiga contradição 9 virou 8 |

Referências cruzadas conferidas: "(ABE-04)" na contradição 2 foi atualizada para "(ABE-03)"; menções a RF-15 na autoverificação foram atualizadas para RF-14; a menção à contradição 8 em 7.1 foi removida. As demais referências (DEC-01, DEC-02, DEC-05, DEC-06, DEC-07, DEC-09, RF-04, RF-07, RF-11, RNF-02, RNF-08, ADI-01, contradição 6) apontam para IDs que não mudaram. A seção de autoverificação passou de 5 para 7 por causa das duas seções novas.

### 7.7 Itens com dúvida de classificação
- DEC-04: pode ser RESTRICAO (limitação conhecida) em vez de DECISAO; mantive como decisão porque o grupo escolheu single-worker "por enquanto".
- DEC-06: não houve "decidido" explícito na hora; o fechamento vem só do resumo de [09:48] confirmado em [09:49].
- DEC-07: o "Decidido" foi dito pela Sofia, não pela líder; considerado fechado pelo resumo confirmado em [09:49].
- DEC-12 e DEC-13: decididas após a saída de Marcos e Sofia ([09:50]), com só três participantes.
- RF-06: a parte "filtrar na inserção" é decisão de implementação acordada por Marcos, Bruno e Diego, mas sem fechamento da Larissa e fora do resumo; mantive como RF.
- RF-13: está no resumo confirmado, podendo ser DECISAO; classifiquei pela função principal (regra de acesso).
- RF-14: descrição do funcionamento do worker dada por Diego, sem fechamento explícito; o status "falhou" convive mal com a DLQ separada (contradição 6).
- RNF-02: sobrepõe DEC-02; mantido como RNF por tratar de latência aceita.
- RES-06: sobrepõe DEC-09; mantido como restrição pelo "não vamos botar nada novo".
- ADI-02: o resumo diz "fora de escopo" e Larissa diz "agora não" e "projeto separado"; pode ser DESCARTADO.
- ABE-01: pode ser ADIADO ("observar e decidir depois"), mas Diego pediu explicitamente registro como ponto em aberto.
- DEC-14: fechamento implícito (aprovação de Diego e ausência de objeção da Larissa em [09:42]); não consta no resumo de [09:48]. Reclassificada de EM_ABERTO para DECISAO pela revisão humana.
