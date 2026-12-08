# Tracker de rastreabilidade: Sistema de Webhooks de Notificação de Pedidos

Liga cada item identificável de docs/PRD.md, docs/RFC.md, docs/FDD.md e docs/adrs/ADR-*.md à sua origem: uma fala de TRANSCRICAO.md ou um arquivo real do código. notas/inventario.md foi usado só para localizar falas e não aparece como origem.

## Cobertura

| Documento | Itens identificáveis | Linhas na tabela | Sem origem direta |
|---|---|---|---|
| docs/PRD.md | 59 | 57 | 2 |
| docs/RFC.md | 36 | 36 | 0 |
| docs/adrs/ADR-*.md | 8 | 8 | 0 |
| docs/FDD.md | 102 | 97 | 5 |
| Total | 205 | 198 | 7 |

- Cobertura: 198 de 205 itens com linha na tabela (96.6%; meta: 80%).
- Linhas com Fonte = TRANSCRICAO e timestamp válido: 165 de 198 (83.3%; meta: 70%).
- Linhas com Fonte = CODIGO e caminho real: 33 (meta: 5).
- Itens sem origem direta: 7 (seção "Itens sem origem direta").

Contagem dos itens identificáveis: um item por linha de tabela, bloco numerado ou bullet das seções pedidas (PRD: RF, RNF, objetivos, fora de escopo, riscos R1 a R6, dependências e decisões; RFC: alternativas da tabela e da nota de parâmetros, Q1 a Q3 e lacunas, impacto, riscos, limitações e divergências; ADRs: uma decisão por arquivo).
No FDD contam os fluxos 4.1 a 4.4, os endpoints E1 a E7 e a chamada ao cliente (6.2), as linhas da matriz de erros, as invariantes I1 a I10 com I1a, as linhas da tabela 5.1, os objetivos O1 a O9 e as hipóteses H1 a H34; hipóteses do PRD fora dessas seções (HP1, HP2, HP7, HP8) não foram contadas.

## Tabela de rastreabilidade

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| PRD-RF-001 | docs/PRD.md | Requisito Funcional | Notificação a cada mudança de status para endpoints ativos que assinam o novo status | TRANSCRICAO | [09:40] Bruno |
| PRD-RF-002 | docs/PRD.md | Requisito Funcional | Cadastro de endpoint https com status de interesse; secret gerada pela plataforma e mostrada uma vez | TRANSCRICAO | [09:31] Marcos |
| PRD-RF-003 | docs/PRD.md | Requisito Funcional | Listagem dos endpoints de um cliente, sem a secret | TRANSCRICAO | [09:33] Bruno |
| PRD-RF-004 | docs/PRD.md | Requisito Funcional | Edição e ativação de endpoint (endereço, status de interesse, estado ativo) | TRANSCRICAO | [09:33] Bruno |
| PRD-RF-005 | docs/PRD.md | Requisito Funcional | Remoção de endpoint, que deixa de gerar avisos | TRANSCRICAO | [09:33] Bruno |
| PRD-RF-006 | docs/PRD.md | Requisito Funcional | Filtro de status por endpoint aplicado na inserção da outbox | TRANSCRICAO | [09:34] Bruno |
| PRD-RF-007 | docs/PRD.md | Requisito Funcional | Troca de secret sob pedido; a antiga vale mais 24 h | TRANSCRICAO | [09:21] Sofia |
| PRD-RF-008 | docs/PRD.md | Requisito Funcional | Aviso assinado com HMAC-SHA256 e com identificador do evento e do endpoint | TRANSCRICAO | [09:22] Sofia |
| PRD-RF-009 | docs/PRD.md | Requisito Funcional | Conteúdo enxuto, sem itens, congelado no momento da mudança | TRANSCRICAO | [09:43] Diego |
| PRD-RF-010 | docs/PRD.md | Requisito Funcional | Reenvio automático 1m/5m/30m/2h/12h e fila de falhas com motivo | TRANSCRICAO | [09:17] Diego |
| PRD-RF-011 | docs/PRD.md | Requisito Funcional | Histórico das últimas 100 entregas de um endpoint | TRANSCRICAO | [09:34] Marcos |
| PRD-RF-012 | docs/PRD.md | Requisito Funcional | Reprocessamento manual da fila de falhas por ADMIN, com autoria registrada | TRANSCRICAO | [09:36] Larissa |
| PRD-RNF-01 | docs/PRD.md | Requisito Não Funcional | Performance: aviso abaixo de 10 s, coleta até 2 s, espera de 10 s, nenhum HTTP na mudança de status | TRANSCRICAO | [09:02] Marcos |
| PRD-RNF-02 | docs/PRD.md | Requisito Não Funcional | Performance: aviso de até 64KB; acima disso não envia nem trunca | TRANSCRICAO | [09:24] Diego |
| PRD-RNF-03 | docs/PRD.md | Requisito Não Funcional | Segurança: HMAC-SHA256 em 100% dos avisos, secret por endpoint, 24 h após troca, só https | TRANSCRICAO | [09:22] Sofia |
| PRD-RNF-04 | docs/PRD.md | Requisito Não Funcional | Autorização: reprocessamento só ADMIN, configuração por role autenticada, revisão de segurança 2 dias úteis | TRANSCRICAO | [09:36] Larissa |
| PRD-RNF-05 | docs/PRD.md | Requisito Não Funcional | Confiabilidade: status e evento gravados juntos, at-least-once, ordem só por pedido com um worker | TRANSCRICAO | [09:06] Diego |
| PRD-RNF-06 | docs/PRD.md | Requisito Não Funcional | Observabilidade: 100% dos reprocessamentos com autor; logs no logger existente | TRANSCRICAO | [09:36] Sofia |
| PRD-RNF-07 | docs/PRD.md | Requisito Não Funcional | Compatibilidade: zero infraestrutura nova, ids UUID e padrões do projeto | TRANSCRICAO | [09:07] Diego |
| PRD-OBJ-01 | docs/PRD.md | Objetivo | Notificar em tempo real: abaixo de 10 s na primeira tentativa | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | docs/PRD.md | Objetivo | Coletar rápido: até 2 s entre mudança de status e coleta | TRANSCRICAO | [09:10] Larissa |
| PRD-OBJ-03 | docs/PRD.md | Objetivo | Nenhum aviso perdido: zero status sem evento ou evento de mudança desfeita | TRANSCRICAO | [09:40] Bruno |
| PRD-OBJ-04 | docs/PRD.md | Objetivo | Resistir a indisponibilidade do cliente: reenvios cobrem quase 15 h | TRANSCRICAO | [09:17] Diego |
| PRD-OBJ-05 | docs/PRD.md | Objetivo | Avisos seguros: 100% assinados e 100% dos endereços em https | TRANSCRICAO | [09:22] Sofia |
| PRD-OBJ-06 | docs/PRD.md | Objetivo | Reprocessamento auditável: 100% dos replays com autor registrado | TRANSCRICAO | [09:36] Sofia |
| PRD-OBJ-07 | docs/PRD.md | Objetivo | Não aumentar a operação: zero componentes de infraestrutura novos | TRANSCRICAO | [09:07] Diego |
| PRD-OBJ-08 | docs/PRD.md | Objetivo | Reduzir consultas periódicas à listagem de pedidos (HP3, motivada pelo polling relatado) | TRANSCRICAO | [09:00] Marcos |
| PRD-FE-01 | docs/PRD.md | Fora de Escopo | Webhooks de entrada (cliente enviando para a plataforma): descartado | TRANSCRICAO | [09:02] Marcos |
| PRD-FE-02 | docs/PRD.md | Fora de Escopo | Itens do pedido no aviso: descartado, o cliente consulta o pedido | TRANSCRICAO | [09:43] Diego |
| PRD-FE-03 | docs/PRD.md | Fora de Escopo | Aviso por email quando o webhook do cliente falha: próxima fase | TRANSCRICAO | [09:37] Larissa |
| PRD-FE-04 | docs/PRD.md | Fora de Escopo | Painel visual para o cliente: adiado, projeto do time de frontend | TRANSCRICAO | [09:40] Larissa |
| PRD-FE-05 | docs/PRD.md | Fora de Escopo | Endurecer as permissões de configuração: adiado | TRANSCRICAO | [09:37] Sofia |
| PRD-FE-06 | docs/PRD.md | Fora de Escopo | Rate limiting de envio por cliente: em aberto, observar e decidir depois | TRANSCRICAO | [09:39] Larissa |
| PRD-FE-07 | docs/PRD.md | Fora de Escopo | Aviso na criação do pedido: em aberto, status PENDING gravado fora de changeStatus | CODIGO | src/modules/orders/order.service.ts |
| PRD-RISCO-01 | docs/PRD.md | Risco | R1: atraso na entrega e perda da Atlas | TRANSCRICAO | [09:00] Marcos |
| PRD-RISCO-02 | docs/PRD.md | Risco | R2: usuário autenticado altera webhooks de outro cliente | TRANSCRICAO | [09:37] Sofia |
| PRD-RISCO-03 | docs/PRD.md | Risco | R3: cliente lento atrasa os avisos de todos | TRANSCRICAO | [09:42] Diego |
| PRD-RISCO-04 | docs/PRD.md | Risco | R4: cliente processa o mesmo aviso duas vezes | TRANSCRICAO | [09:25] Diego |
| PRD-RISCO-05 | docs/PRD.md | Risco | R5: secret exposta | TRANSCRICAO | [09:22] Diego |
| PRD-RISCO-06 | docs/PRD.md | Risco | R6: aviso acima de 64KB não chega ao cliente | TRANSCRICAO | [09:24] Diego |
| PRD-DEP-01 | docs/PRD.md | Dependência | Técnica: MySQL existente | TRANSCRICAO | [09:07] Diego |
| PRD-DEP-02 | docs/PRD.md | Dependência | Técnica: ambiente que mantenha o processo de envio em pé, separado da API | TRANSCRICAO | [09:11] Diego |
| PRD-DEP-03 | docs/PRD.md | Dependência | Técnica: controle de role ADMIN existente (requireRole) | CODIGO | src/middlewares/auth.middleware.ts |
| PRD-DEP-04 | docs/PRD.md | Dependência | Organizacional: portal de desenvolvedor com at-least-once e guia de integração (Marcos) | TRANSCRICAO | [09:26] Marcos |
| PRD-DEP-05 | docs/PRD.md | Dependência | Organizacional: revisão de segurança da Sofia antes do deploy | TRANSCRICAO | [09:46] Sofia |
| PRD-DEP-06 | docs/PRD.md | Dependência | Organizacional: revisão do desenho com Bruno e Diego antes de codar | TRANSCRICAO | [09:50] Larissa |
| PRD-DEP-07 | docs/PRD.md | Dependência | Organizacional: confirmação do prazo com a Atlas | TRANSCRICAO | [09:47] Marcos |
| PRD-DEP-08 | docs/PRD.md | Dependência | Organizacional (HP6): decidir antes do deploy quem gerencia webhooks de qual cliente | TRANSCRICAO | [09:37] Sofia |
| PRD-DEP-09 | docs/PRD.md | Dependência | Externa: clientes com https, resposta em até 10 s, validação de assinatura e deduplicação | TRANSCRICAO | [09:23] Sofia |
| PRD-DEC-01 | docs/PRD.md | Decisão | Outbox no MySQL, na transação do status (ADR-001) | TRANSCRICAO | [09:08] Larissa |
| PRD-DEC-02 | docs/PRD.md | Decisão | Envio em processo separado, lendo a cada 2 s (ADR-002) | TRANSCRICAO | [09:10] Larissa |
| PRD-DEC-03 | docs/PRD.md | Decisão | Reenvio 1m/5m/30m/2h/12h e fila de falhas (ADR-003) | TRANSCRICAO | [09:17] Larissa |
| PRD-DEC-04 | docs/PRD.md | Decisão | HMAC-SHA256 com secret por endpoint (ADR-004) | TRANSCRICAO | [09:22] Sofia |
| PRD-DEC-05 | docs/PRD.md | Decisão | At-least-once com identificador por evento (ADR-005) | TRANSCRICAO | [09:26] Larissa |
| PRD-DEC-06 | docs/PRD.md | Decisão | Reuso dos padrões do projeto (ADR-006) | TRANSCRICAO | [09:30] Larissa |
| PRD-DEC-07 | docs/PRD.md | Decisão | Conteúdo congelado na mudança, snapshot (ADR-007) | TRANSCRICAO | [09:52] Bruno |
| PRD-DEC-08 | docs/PRD.md | Decisão | Ponto de entrada único pedidos-webhooks recebendo a transação (ADR-008) | TRANSCRICAO | [09:41] Diego |
| RFC-ALT-01 | docs/RFC.md | Alternativa Descartada | Disparo síncrono no serviço de pedidos | TRANSCRICAO | [09:04] Bruno |
| RFC-ALT-02 | docs/RFC.md | Alternativa Descartada | Fila em Redis Streams ou Redis Cluster | TRANSCRICAO | [09:07] Diego |
| RFC-ALT-03 | docs/RFC.md | Alternativa Descartada | Trigger do banco para worker reativo | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-04 | docs/RFC.md | Alternativa Descartada | Secret global da plataforma | TRANSCRICAO | [09:21] Sofia |
| RFC-ALT-05 | docs/RFC.md | Alternativa Descartada | Exactly-once | TRANSCRICAO | [09:25] Diego |
| RFC-ALT-06 | docs/RFC.md | Alternativa Descartada | Worker dentro da instância da API (alternativa de parâmetro) | TRANSCRICAO | [09:11] Diego |
| RFC-ALT-07 | docs/RFC.md | Alternativa Descartada | Retry indefinido com backoff (alternativa de parâmetro) | TRANSCRICAO | [09:15] Diego |
| RFC-ALT-08 | docs/RFC.md | Alternativa Descartada | Apenas 3 tentativas de retry (alternativa de parâmetro) | TRANSCRICAO | [09:16] Diego |
| RFC-ALT-09 | docs/RFC.md | Alternativa Descartada | DLQ como status failed na própria outbox (alternativa de modelagem) | TRANSCRICAO | [09:18] Diego |
| RFC-ALT-10 | docs/RFC.md | Alternativa Descartada | Guardar só order_id e montar o conteúdo no envio (alternativa de modelagem) | TRANSCRICAO | [09:52] Larissa |
| RFC-QA-01 | docs/RFC.md | Questão em Aberto | Q1: rate limiting de envio por cliente | TRANSCRICAO | [09:39] Diego |
| RFC-QA-02 | docs/RFC.md | Questão em Aberto | Q2: como o cliente é identificado na configuração (body ou path) e regra de autorização | TRANSCRICAO | [09:32] Larissa |
| RFC-QA-03 | docs/RFC.md | Questão em Aberto | Q3: prazo de entrega (fim do trimestre ou fim de novembro, três sprints) | TRANSCRICAO | [09:45] Marcos |
| RFC-QA-04 | docs/RFC.md | Questão em Aberto | Lacuna: escopo da meta de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| RFC-QA-05 | docs/RFC.md | Questão em Aberto | Lacuna: ordem por pedido com retry | TRANSCRICAO | [09:13] Larissa |
| RFC-QA-06 | docs/RFC.md | Questão em Aberto | Lacuna: se 5 tentativas inclui o envio original e papel do status de falha da outbox | TRANSCRICAO | [09:17] Diego |
| RFC-QA-07 | docs/RFC.md | Questão em Aberto | Lacuna: se o replay da DLQ mantém o identificador original do evento | TRANSCRICAO | [09:18] Diego |
| RFC-QA-08 | docs/RFC.md | Questão em Aberto | Lacuna: o que exatamente é assinado e quando começa a janela de 24h | TRANSCRICAO | [09:22] Sofia |
| RFC-QA-09 | docs/RFC.md | Questão em Aberto | Lacuna: horário do evento versus do envio e etapa em que o limite de 64KB gera erro | TRANSCRICAO | [09:44] Diego |
| RFC-QA-10 | docs/RFC.md | Questão em Aberto | Lacuna: se a criação do pedido (status PENDING no método create) gera notificação | CODIGO | src/modules/orders/order.service.ts |
| RFC-IMP-01 | docs/RFC.md | Trade-off | Transação de status ganha escrita e consulta; falha na outbox passa a impedir a mudança | TRANSCRICAO | [09:40] Bruno |
| RFC-IMP-02 | docs/RFC.md | Trade-off | Entra um processo novo para operar (worker) | TRANSCRICAO | [09:11] Diego |
| RFC-IMP-03 | docs/RFC.md | Trade-off | O banco passa a guardar secrets de clientes | TRANSCRICAO | [09:21] Bruno |
| RFC-RISCO-01 | docs/RFC.md | Risco | Carga extra na transação crítica e crescimento contínuo da outbox, sem arquivamento | TRANSCRICAO | [09:08] Diego |
| RFC-RISCO-02 | docs/RFC.md | Risco | Secrets expostas em log: o redact atual do logger não cobre secret de webhook | CODIGO | src/shared/logger/index.ts |
| RFC-RISCO-03 | docs/RFC.md | Risco | Clientes que ignorem a deduplicação processam eventos repetidos | TRANSCRICAO | [09:26] Marcos |
| RFC-RISCO-04 | docs/RFC.md | Risco | Entrega depende da revisão de segurança da Sofia, dois dias úteis antes do deploy | TRANSCRICAO | [09:46] Sofia |
| RFC-RISCO-05 | docs/RFC.md | Risco | Decisões de UUID e snapshot tomadas sem Marcos e Sofia | TRANSCRICAO | [09:51] Larissa |
| RFC-LIM-01 | docs/RFC.md | Restrição | Limitação: ordem garantida só por pedido e com um único worker | TRANSCRICAO | [09:13] Larissa |
| RFC-LIM-02 | docs/RFC.md | Restrição | Limitação: possíveis duplicatas (at-least-once) | TRANSCRICAO | [09:24] Diego |
| RFC-LIM-03 | docs/RFC.md | Restrição | Limitação: entregas com até quase 15h de atraso e DLQ dependente de ação manual | TRANSCRICAO | [09:17] Diego |
| RFC-DIV-01 | docs/RFC.md | Restrição | Divergência: estoque só é debitado numa transição e reposto no cancelamento | CODIGO | src/modules/orders/order.status.ts |
| RFC-DIV-02 | docs/RFC.md | Restrição | Divergência: tratamento central de erros não cobre o worker e trata só P2002 e P2025 do Prisma | CODIGO | src/middlewares/error.middleware.ts |
| RFC-DIV-03 | docs/RFC.md | Restrição | Divergência: recusa de URL http sai como VALIDATION_ERROR, não com código do módulo | CODIGO | src/middlewares/validate.middleware.ts |
| RFC-DIV-04 | docs/RFC.md | Restrição | Divergência: não há vínculo entre usuário e cliente; roles só ADMIN e OPERATOR | CODIGO | prisma/schema.prisma |
| RFC-DIV-05 | docs/RFC.md | Restrição | Divergência: logs do worker sairão com o mesmo base.service da API | CODIGO | src/shared/logger/index.ts |
| ADR-001 | docs/adrs/ADR-001-padrao-outbox-no-mysql-na-transacao-de-status.md | Decisão | Outbox no MySQL existente, gravada na mesma transação da mudança de status | TRANSCRICAO | [09:08] Larissa |
| ADR-002 | docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md | Decisão | Worker único em processo separado, lendo a outbox por polling de 2 segundos | TRANSCRICAO | [09:10] Larissa |
| ADR-003 | docs/adrs/ADR-003-retry-com-backoff-e-dlq-em-tabela-separada.md | Decisão | 5 tentativas com backoff 1m/5m/30m/2h/12h, DLQ em tabela separada, replay só ADMIN | TRANSCRICAO | [09:17] Larissa |
| ADR-004 | docs/adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md | Decisão | HMAC-SHA256 com secret por endpoint e rotação com 24h de convivência | TRANSCRICAO | [09:22] Sofia |
| ADR-005 | docs/adrs/ADR-005-garantia-at-least-once-com-x-event-id.md | Decisão | Garantia at-least-once com X-Event-Id para deduplicação no cliente | TRANSCRICAO | [09:26] Larissa |
| ADR-006 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Decisão | Reuso dos padrões existentes de módulo, erros, log, validação, autorização e ids | TRANSCRICAO | [09:30] Larissa |
| ADR-007 | docs/adrs/ADR-007-snapshot-do-payload-na-insercao-da-outbox.md | Decisão | Payload do evento gravado pronto (snapshot) na inserção da outbox | TRANSCRICAO | [09:52] Bruno |
| ADR-008 | docs/adrs/ADR-008-integracao-orders-webhooks-por-funcao-na-transacao.md | Decisão | Integração orders-webhooks por publishWebhookEvent recebendo a transação corrente | TRANSCRICAO | [09:41] Diego |
| FDD-FLUXO-01 | docs/FDD.md | Requisito Funcional | Fluxo 4.1: criação do evento na outbox dentro da transação de changeStatus | TRANSCRICAO | [09:40] Bruno |
| FDD-FLUXO-02 | docs/FDD.md | Requisito Funcional | Fluxo 4.2: processamento pelo worker, polling, assinatura e envio | TRANSCRICAO | [09:09] Diego |
| FDD-FLUXO-03 | docs/FDD.md | Requisito Funcional | Fluxo 4.3: retry com backoff pela tabela 1m/5m/30m/2h/12h | TRANSCRICAO | [09:17] Diego |
| FDD-FLUXO-04 | docs/FDD.md | Requisito Funcional | Fluxo 4.4: movimento para a DLQ e replay manual por ADMIN | TRANSCRICAO | [09:18] Diego |
| FDD-CONTRATO-01 | docs/FDD.md | Contrato | E1: POST /api/v1/webhooks cadastra webhook e devolve a secret uma vez | TRANSCRICAO | [09:31] Marcos |
| FDD-CONTRATO-02 | docs/FDD.md | Contrato | E2: GET /api/v1/webhooks/customers/:customerId lista webhooks sem secret | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-03 | docs/FDD.md | Contrato | E3: PATCH /api/v1/webhooks/:id edita url, statuses e active | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-04 | docs/FDD.md | Contrato | E4: DELETE /api/v1/webhooks/:id remove webhook (exclusão lógica) | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-05 | docs/FDD.md | Contrato | E5: POST /api/v1/webhooks/:id/rotate-secret rotaciona a secret com 24h de convivência | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-06 | docs/FDD.md | Contrato | E6: GET /api/v1/webhooks/:id/deliveries devolve as 100 tentativas mais recentes | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-07 | docs/FDD.md | Contrato | E7: POST /api/v1/admin/webhooks/dead-letter/:id/replay, só ADMIN | TRANSCRICAO | [09:35] Diego |
| FDD-CONTRATO-08 | docs/FDD.md | Contrato | Chamada ao cliente: headers X-Event-Id, X-Signature, X-Timestamp, X-Webhook-Id e payload JSON | TRANSCRICAO | [09:44] Diego |
| FDD-ERRO-01 | docs/FDD.md | Erro | WEBHOOK_NOT_FOUND (404): webhook inexistente ou removido | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-02 | docs/FDD.md | Erro | WEBHOOK_INVALID_URL (400): URL sem https; não emitido nesta versão | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-03 | docs/FDD.md | Erro | WEBHOOK_SECRET_REQUIRED: citado, sem condição de disparo (secret gerada pela plataforma) | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-04 | docs/FDD.md | Erro | WEBHOOK_CUSTOMER_NOT_FOUND (404): customerId de E1 ou E2 não existe | TRANSCRICAO | [09:32] Larissa |
| FDD-ERRO-05 | docs/FDD.md | Erro | WEBHOOK_PAYLOAD_TOO_LARGE (interno): payload acima de 65.536 bytes vai para a DLQ | TRANSCRICAO | [09:24] Larissa |
| FDD-ERRO-06 | docs/FDD.md | Erro | WEBHOOK_DEAD_LETTER_NOT_FOUND (404): id de DLQ inexistente no replay | TRANSCRICAO | [09:35] Diego |
| FDD-ERRO-08 | docs/FDD.md | Erro | WEBHOOK_DELIVERY_TIMEOUT (interno): sem resposta em 10s | TRANSCRICAO | [09:42] Diego |
| FDD-ERRO-09 | docs/FDD.md | Erro | WEBHOOK_DELIVERY_NETWORK_ERROR (interno): DNS, conexão recusada, TLS inválido | TRANSCRICAO | [09:14] Larissa |
| FDD-ERRO-10 | docs/FDD.md | Erro | WEBHOOK_DELIVERY_HTTP_ERROR (interno): resposta fora de 2xx | TRANSCRICAO | [09:15] Diego |
| FDD-INV-01 | docs/FDD.md | Restrição | I1: commit da mudança de status se e somente se commit das linhas de outbox (ou DLQ por 64KB) | TRANSCRICAO | [09:06] Diego |
| FDD-INV-02 | docs/FDD.md | Restrição | I1a: tamanho do payload nunca desfaz nem bloqueia mudança de status | TRANSCRICAO | [09:04] Bruno |
| FDD-INV-03 | docs/FDD.md | Restrição | I2: nenhuma chamada HTTP dentro do $transaction de changeStatus | TRANSCRICAO | [09:04] Bruno |
| FDD-INV-04 | docs/FDD.md | Restrição | I3: payload da outbox nunca é alterado após a inserção | TRANSCRICAO | [09:52] Diego |
| FDD-INV-05 | docs/FDD.md | Restrição | I4: X-Event-Id igual em todas as tentativas e no replay | TRANSCRICAO | [09:25] Diego |
| FDD-INV-06 | docs/FDD.md | Restrição | I5: attempts nunca passa de 6 numa linha de outbox | TRANSCRICAO | [09:17] Diego |
| FDD-INV-07 | docs/FDD.md | Restrição | I6: evento em exatamente um estado: outbox (4 status) ou DLQ não reprocessada | TRANSCRICAO | [09:08] Diego |
| FDD-INV-08 | docs/FDD.md | Restrição | I7: toda URL gravada começa com https:// | TRANSCRICAO | [09:23] Sofia |
| FDD-INV-09 | docs/FDD.md | Restrição | I8: secret e previousSecret não aparecem em respostas de E2, E3, E6 nem em log | TRANSCRICAO | [09:22] Diego |
| FDD-INV-10 | docs/FDD.md | Restrição | I9: no máximo um processo worker em execução | TRANSCRICAO | [09:12] Diego |
| FDD-INV-11 | docs/FDD.md | Restrição | I10: todo replay tem log com o id do usuário ADMIN | TRANSCRICAO | [09:36] Sofia |
| FDD-INT-01 | docs/FDD.md | Integração | order.service.ts: changeStatus chama publishWebhookEvent(tx, order, from, to) após o histórico | CODIGO | src/modules/orders/order.service.ts |
| FDD-INT-02 | docs/FDD.md | Integração | app.ts: buildControllers instancia WebhookRepository, WebhookService e WebhookController | CODIGO | src/app.ts |
| FDD-INT-03 | docs/FDD.md | Integração | routes/index.ts: registra /webhooks e /admin/webhooks sob /api/v1 | CODIGO | src/routes/index.ts |
| FDD-INT-04 | docs/FDD.md | Integração | auth.middleware.ts sem mudança: authenticate e requireRole('ADMIN') reaproveitados | CODIGO | src/middlewares/auth.middleware.ts |
| FDD-INT-05 | docs/FDD.md | Integração | validate.middleware.ts sem mudança: schemas Zod do módulo, regra https sai como VALIDATION_ERROR | CODIGO | src/middlewares/validate.middleware.ts |
| FDD-INT-06 | docs/FDD.md | Integração | http-errors.ts e errors/index.ts: novas subclasses 404 de AppError com códigos WEBHOOK_ | CODIGO | src/shared/errors/http-errors.ts |
| FDD-INT-07 | docs/FDD.md | Integração | error.middleware.ts sem mudança: erros HTTP do módulo saem no formato padrão; worker trata localmente | CODIGO | src/middlewares/error.middleware.ts |
| FDD-INT-08 | docs/FDD.md | Integração | env.ts: três variáveis novas no envSchema; worker também exige JWT_SECRET | CODIGO | src/config/env.ts |
| FDD-INT-09 | docs/FDD.md | Integração | database.ts sem mudança: worker importa prisma, instância própria por processo | CODIGO | src/config/database.ts |
| FDD-INT-10 | docs/FDD.md | Integração | logger/index.ts: redactPaths ganha *.secret e *.previousSecret; worker usa logger.child | CODIGO | src/shared/logger/index.ts |
| FDD-INT-11 | docs/FDD.md | Integração | server.ts sem mudança: molde do bootstrap e encerramento de src/worker.ts (novo) | CODIGO | src/server.ts |
| FDD-INT-12 | docs/FDD.md | Integração | schema.prisma: quatro modelos e dois enums novos; Customer ganha relação webhooks | CODIGO | prisma/schema.prisma |
| FDD-INT-13 | docs/FDD.md | Integração | package.json: scripts worker e worker:dev; nenhuma dependência nova | CODIGO | package.json |
| FDD-INT-14 | docs/FDD.md | Integração | tests/setup.ts: beforeEach limpa as tabelas de webhook antes de customer | CODIGO | tests/setup.ts |
| FDD-INT-15 | docs/FDD.md | Integração | src/worker.ts (novo): entry-point do worker | TRANSCRICAO | [09:11] Larissa |
| FDD-INT-16 | docs/FDD.md | Integração | webhook.controller.ts (novo): controller HTTP no estilo de CustomerController | TRANSCRICAO | [09:27] Bruno |
| FDD-INT-17 | docs/FDD.md | Integração | webhook.service.ts (novo): regras de cadastro, rotação, histórico e replay | TRANSCRICAO | [09:27] Bruno |
| FDD-INT-18 | docs/FDD.md | Integração | webhook.repository.ts (novo): acesso a webhookEndpoint, webhookDeadLetter, webhookDelivery | TRANSCRICAO | [09:27] Bruno |
| FDD-INT-19 | docs/FDD.md | Integração | webhook.routes.ts (novo): buildWebhookRouter e buildWebhookAdminRouter | TRANSCRICAO | [09:27] Bruno |
| FDD-INT-20 | docs/FDD.md | Integração | webhook.schemas.ts (novo): schemas Zod de body e params | TRANSCRICAO | [09:27] Bruno |
| FDD-INT-21 | docs/FDD.md | Integração | webhook.publisher.ts (novo): publishWebhookEvent, ponto de entrada usado por orders | TRANSCRICAO | [09:41] Bruno |
| FDD-INT-22 | docs/FDD.md | Integração | webhook.processor.ts (novo): ciclo do worker | TRANSCRICAO | [09:28] Bruno |
| FDD-INT-23 | docs/FDD.md | Integração | webhook.signature.ts (novo): geração de secret e assinatura HMAC | TRANSCRICAO | [09:22] Sofia |
| FDD-INT-24 | docs/FDD.md | Integração | Migration de webhooks (novo) gerada pelo script db:migrate | CODIGO | package.json |
| FDD-INT-25 | docs/FDD.md | Integração | tests/webhooks.test.ts (novo): testes de API e de integração com changeStatus | TRANSCRICAO | [09:46] Larissa |
| FDD-OBJ-01 | docs/FDD.md | Objetivo | O1: atomicidade entre status e evento, zero divergências | TRANSCRICAO | [09:40] Bruno |
| FDD-OBJ-02 | docs/FDD.md | Objetivo | O2: isolamento da transação de status, zero chamadas HTTP em changeStatus | TRANSCRICAO | [09:04] Bruno |
| FDD-OBJ-03 | docs/FDD.md | Objetivo | O3: coleta em até 2s e ponta a ponta abaixo de 10s na primeira tentativa | TRANSCRICAO | [09:10] Larissa |
| FDD-OBJ-04 | docs/FDD.md | Objetivo | O4: fim definido para todo evento, no máximo 6 envios, DELIVERED ou DLQ | TRANSCRICAO | [09:17] Diego |
| FDD-OBJ-05 | docs/FDD.md | Objetivo | O5: at-least-once com mesmo X-Event-Id em tentativas e replay | TRANSCRICAO | [09:25] Diego |
| FDD-OBJ-06 | docs/FDD.md | Objetivo | O6: 100% das chamadas assinadas, 100% das URLs https, timeout de 10s | TRANSCRICAO | [09:20] Sofia |
| FDD-OBJ-07 | docs/FDD.md | Objetivo | O7: payload de no máximo 64KB e bytes idênticos entre tentativas | TRANSCRICAO | [09:24] Larissa |
| FDD-OBJ-08 | docs/FDD.md | Objetivo | O8: 100% dos replays com log do id do ADMIN | TRANSCRICAO | [09:36] Sofia |
| FDD-OBJ-09 | docs/FDD.md | Objetivo | O9: zero serviços novos no docker-compose e zero dependências novas | TRANSCRICAO | [09:07] Diego |
| FDD-HIP-01 | docs/FDD.md | Hipótese | H1: meta de 10s vale do commit até 2xx na primeira tentativa | TRANSCRICAO | [09:02] Marcos |
| FDD-HIP-02 | docs/FDD.md | Hipótese | H2: evento em backoff não bloqueia eventos posteriores do mesmo pedido | TRANSCRICAO | [09:13] Larissa |
| FDD-HIP-03 | docs/FDD.md | Hipótese | H3: 5 tentativas = envio original mais 5 retries (6 envios) | TRANSCRICAO | [09:17] Diego |
| FDD-HIP-04 | docs/FDD.md | Hipótese | H4: status falhou da outbox significa aguardando próxima tentativa | TRANSCRICAO | [09:08] Diego |
| FDD-HIP-05 | docs/FDD.md | Hipótese | H5: replay mantém o event_id original; id da outbox é o event_id | TRANSCRICAO | [09:25] Diego |
| FDD-HIP-06 | docs/FDD.md | Hipótese | H6: HMAC sobre os bytes exatos do corpo, formato sha256=<hex>, sem X-Timestamp | TRANSCRICAO | [09:22] Sofia |
| FDD-HIP-07 | docs/FDD.md | Hipótese | H7: janela de 24h começa na rotação; X-Signature leva as duas assinaturas | TRANSCRICAO | [09:21] Sofia |
| FDD-HIP-08 | docs/FDD.md | Hipótese | H8: timestamp do payload é a mudança de status; X-Timestamp é cada tentativa | TRANSCRICAO | [09:44] Diego |
| FDD-HIP-09 | docs/FDD.md | Hipótese | H9: limite de 65.536 bytes verificado na inserção; excesso vai à DLQ sem desfazer o status | TRANSCRICAO | [09:24] Larissa |
| FDD-HIP-10 | docs/FDD.md | Hipótese | H10: criação do pedido (método create) não gera evento nesta fase | CODIGO | src/modules/orders/order.service.ts |
| FDD-HIP-11 | docs/FDD.md | Hipótese | H11: customerId no body no cadastro e no path na listagem; rotas não nomeadas definidas | TRANSCRICAO | [09:32] Larissa |
| FDD-HIP-12 | docs/FDD.md | Hipótese | H12: lista de status comparada com to_status; PENDING não aceito | TRANSCRICAO | [09:33] Marcos |
| FDD-HIP-13 | docs/FDD.md | Hipótese | H13: uma linha de outbox por par evento e webhook interessado | TRANSCRICAO | [09:44] Sofia |
| FDD-HIP-14 | docs/FDD.md | Hipótese | H14: active suspende envios; DELETE é exclusão lógica | TRANSCRICAO | [09:21] Bruno |
| FDD-HIP-15 | docs/FDD.md | Hipótese | H15: tabela webhook_deliveries, uma linha por tentativa, 100 mais recentes | TRANSCRICAO | [09:34] Marcos |
| FDD-HIP-16 | docs/FDD.md | Hipótese | H16: batch de 10 eventos; intervalo de 2s contado do fim do ciclo | TRANSCRICAO | [09:08] Diego |
| FDD-HIP-17 | docs/FDD.md | Hipótese | H17: eventos do batch enviados em sequência por createdAt | TRANSCRICAO | [09:12] Diego |
| FDD-HIP-20 | docs/FDD.md | Hipótese | H20: secret de 32 bytes de crypto.randomBytes em hex, devolvida só na criação e rotação | TRANSCRICAO | [09:31] Marcos |
| FDD-HIP-21 | docs/FDD.md | Hipótese | H21: arquivo de processamento é webhook.processor.ts | TRANSCRICAO | [09:28] Bruno |
| FDD-HIP-22 | docs/FDD.md | Hipótese | H22: publishWebhookEvent fica em webhook.publisher.ts | TRANSCRICAO | [09:41] Bruno |
| FDD-HIP-23 | docs/FDD.md | Hipótese | H23: JSON camelCase, listagem com paginated, erros no formato do errorMiddleware | CODIGO | src/shared/http/response.ts |
| FDD-HIP-24 | docs/FDD.md | Hipótese | H24: WEBHOOK_POLL_INTERVAL_MS, WEBHOOK_HTTP_TIMEOUT_MS e WEBHOOK_BATCH_SIZE no envSchema | CODIGO | src/config/env.ts |
| FDD-HIP-25 | docs/FDD.md | Hipótese | H25: métricas derivadas de logs e SQL, sem biblioteca nova; correlação por event_id | CODIGO | package.json |
| FDD-HIP-26 | docs/FDD.md | Hipótese | H26: worker usa logger.child e redactPaths ganha *.secret e *.previousSecret | CODIGO | src/shared/logger/index.ts |
| FDD-HIP-27 | docs/FDD.md | Hipótese | H27: replay responde 200, zera tentativas e marca replayedAt e replayedById | TRANSCRICAO | [09:18] Diego |
| FDD-HIP-28 | docs/FDD.md | Hipótese | H28: tabelas novas guardam orderId sem chave estrangeira para orders | CODIGO | src/modules/orders/order.service.ts |
| FDD-HIP-29 | docs/FDD.md | Hipótese | H29: único event_type order.status_changed; único campo extra total_cents | TRANSCRICAO | [09:43] Diego |
| FDD-HIP-30 | docs/FDD.md | Hipótese | H30: scripts worker e worker:dev espelhando start e dev | CODIGO | package.json |
| FDD-HIP-31 | docs/FDD.md | Hipótese | H31: recusa de URL http sai como VALIDATION_ERROR | CODIGO | src/middlewares/validate.middleware.ts |
| FDD-HIP-33 | docs/FDD.md | Hipótese | H33: alertas: pendente acima de 10s, worker sem ciclo por 30s, nova entrada na DLQ | TRANSCRICAO | [09:02] Marcos |
| FDD-HIP-34 | docs/FDD.md | Hipótese | H34: fetch nativo com AbortSignal.timeout e módulo crypto nativo | CODIGO | package.json |

## Itens sem origem direta

Itens identificáveis que não têm fala nem arquivo que os sustente; por isso ficaram fora da tabela.

| ID | Documento | Tipo | Conteúdo (resumo) | Motivo |
|---|---|---|---|---|
| PRD-OBJ-09 | docs/PRD.md | Objetivo | Adoção: 3 de 3 clientes com webhook ativo em produção (HP4) | Meta de produto própria do PRD (HP4); a reunião não definiu meta de adoção |
| PRD-OBJ-10 | docs/PRD.md | Objetivo | Saúde das entregas: taxa de sucesso por cliente, sem meta (HP5) | Métrica própria do PRD (HP5); a reunião não pediu acompanhamento de taxa de sucesso |
| FDD-ERRO-07 | docs/FDD.md | Erro | WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED (409): registro de DLQ já reprocessado | Deriva da H27 (proteção contra replay duplicado), que a reunião não discutiu |
| FDD-ERRO-11 | docs/FDD.md | Erro | WEBHOOK_ENDPOINT_INACTIVE (interno): webhook inativo ou removido no envio vai para a DLQ | Comportamento com webhook inativo no envio não foi definido na reunião (deriva da H14) |
| FDD-HIP-18 | docs/FDD.md | Hipótese | H18: PROCESSING com lockedAt acima de 60s volta a PENDING; falha de banco não encerra o worker | Recuperação de queda do worker ou do banco não foi discutida; [09:24] Diego só justifica que reenviar é aceitável |
| FDD-HIP-19 | docs/FDD.md | Hipótese | H19: só 2xx é sucesso; 3xx, 4xx, 5xx, rede e timeout seguem a mesma política | A reunião não diferenciou códigos de resposta (o próprio FDD registra isso) |
| FDD-HIP-32 | docs/FDD.md | Hipótese | H32: não há endpoint de listagem da DLQ; ADMIN obtém o id por log ou SQL | Listagem da DLQ não foi discutida na reunião |
