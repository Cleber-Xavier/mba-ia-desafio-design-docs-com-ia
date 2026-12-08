### PRD: Order Management System, Sistema de Webhooks de Notificação de Pedidos

Versão: 1.0 | Data: 2026-12-08 | Responsável: Cleber Xavier

Origem: reunião técnica de quinta-feira (data não registrada na transcrição)

Documentos relacionados:
- [RFC: Sistema de Webhooks de Notificação de Pedidos](RFC.md)
- [FDD: Sistema de Webhooks de Notificação de Pedidos](FDD.md)
- [Índice de ADRs](adrs/README.md):
  [ADR-001](adrs/ADR-001-padrao-outbox-no-mysql-na-transacao-de-status.md),
  [ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md),
  [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq-em-tabela-separada.md),
  [ADR-004](adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md),
  [ADR-005](adrs/ADR-005-garantia-at-least-once-com-x-event-id.md),
  [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md),
  [ADR-007](adrs/ADR-007-snapshot-do-payload-na-insercao-da-outbox.md),
  [ADR-008](adrs/ADR-008-integracao-orders-webhooks-por-funcao-na-transacao.md)

Convenções: falas da reunião aparecem como [hh:mm] Nome. O que não está nas fontes aparece como "Hipótese:". Hipóteses herdadas do FDD mantêm o identificador do FDD (H1 a H34); hipóteses próprias deste PRD usam HP1, HP2...

### Resumo

Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) pediram formalmente para ser avisados quando o status dos seus pedidos muda, em vez de consultar a API de pedidos de tempos em tempos ([09:00] Marcos). A Atlas sinalizou que pode migrar para um concorrente se a entrega não acontecer ([09:00] Marcos). Esta feature entrega notificações automáticas de mudança de status por webhook, apenas da plataforma para o cliente ([09:02] Marcos), em menos de 10 segundos ([09:02] Marcos), assinadas, com reenvio automático em caso de falha, histórico de entregas consultável e reprocessamento manual por administrador. A solução usa a infraestrutura que já existe, sem componentes novos ([09:07] Diego). O detalhe técnico está no [RFC](RFC.md), nos [ADRs](adrs/README.md) e no [FDD](FDD.md).

### Contexto e problema

#### Problema e motivação

- Hoje os clientes descobrem mudanças de status consultando a API de pedidos periodicamente, o que deixa a integração "lenta e cara pra eles" ([09:00] Marcos).
- O pedido é formal e vem de três clientes B2B ao mesmo tempo ([09:00] Marcos).
- Há risco comercial explícito: a Atlas "chegou a sugerir" migrar para o concorrente se a entrega não acontecer no prazo ([09:00] Marcos).
- Para os clientes, "tempo real" é qualquer coisa abaixo de 10 segundos; o importante é não precisar atualizar manualmente ([09:02] Marcos).
- Os clientes não pediram ordem global de eventos; querem saber se cada pedido mudou ([09:14] Marcos).

#### Público-alvo e cenários de uso

| Público | Cenário de uso | Origem |
|---|---|---|
| Sistemas dos clientes B2B (Atlas Comercial, MaxDistribuição, Nova Cargo) | Receber, num endereço https próprio, um aviso a cada mudança de status de pedido que lhes interessa, validar que veio da plataforma e descartar repetições | [09:00] Marcos; [09:20] Sofia; [09:25] Diego |
| Usuários autenticados da plataforma que representam o cliente, além de operadores | Cadastrar, listar, editar, remover endpoints de webhook, trocar a secret e consultar o histórico de entregas pela API | [09:32] Marcos; [09:37] Sofia |
| Administrador da plataforma (role ADMIN) | Reprocessar manualmente um evento que esgotou as tentativas de entrega | [09:36] Sofia; [09:36] Larissa |
| Product Manager e suporte | Orientar a integração pelo portal de desenvolvedor e investigar reclamações pelo histórico de entregas | [09:26] Marcos; [09:40] Marcos |

Hipótese HP1: o uso do histórico de entregas pelo suporte não foi discutido; foi inferido da finalidade do histórico ([09:34] Marcos).

Observação: o sistema hoje não tem vínculo entre usuário e cliente, então "usuários que representam o cliente" ([09:32] Marcos) não é verificável nesta fase ([FDD](FDD.md), seção 1; [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)).

#### Onde a feature será implantada

- No Order Management System existente: a API de pedidos ganha os endpoints de configuração de webhook e o registro do evento acontece no fluxo atual de mudança de status de pedido ([09:40] Bruno).
- O envio aos clientes roda num processo novo e separado da API, no mesmo banco e na mesma stack ([09:11] Diego; [09:11] Larissa).
- Banco: o MySQL que já existe, sem infraestrutura nova ([09:07] Diego).
- O deploy passa a ter dois processos (API e worker) com a mesma imagem e a mesma configuração ([FDD](FDD.md), seção 9).

#### Problemas priorizados (com impacto e prioridade)

| # | Problema | Impacto | Prioridade | Origem |
|---|---|---|---|---|
| P1 | Clientes precisam consultar a API repetidamente para saber se um pedido mudou | Integração lenta e cara; risco de perda da Atlas para concorrente | Alta (Hipótese HP2: é o motivo do pedido formal e do risco comercial) | [09:00] Marcos |
| P2 | Avisos não podem se perder nem contradizer o status real do pedido | Cliente tomaria decisão com informação errada ou faltante | Alta (Hipótese HP2) | [09:40] Bruno; [09:41] Diego |
| P3 | Cliente lento ou fora do ar não pode atrapalhar a operação de pedidos | Mudanças de status travadas para todos os clientes | Alta (Hipótese HP2) | [09:04] Bruno |
| P4 | Dados de pedido saem da infraestrutura da plataforma | Cliente precisa confiar na origem e na integridade do aviso | Alta (Hipótese HP2) | [09:19] Sofia |
| P5 | Cliente não tem visibilidade sobre o que foi enviado | Suporte e diagnóstico difíceis | Média (Hipótese HP2) | [09:34] Marcos |

Hipótese HP2: a reunião não atribuiu prioridades formais aos problemas; a prioridade foi inferida do peso dado a cada tema e da presença no resumo final ([09:48] Larissa).

### Objetivos e métricas

| Objetivo | Métrica | Meta | Origem |
|---|---|---|---|
| Notificar o cliente em "tempo real" | Tempo entre a mudança de status e a confirmação de recebimento pelo cliente, na primeira tentativa | Abaixo de 10 segundos | [09:02] Marcos; escopo da medição: Hipótese H1 do [FDD](FDD.md) |
| Coletar o evento rapidamente | Tempo entre a mudança de status e a coleta do evento para envio | Até 2 segundos (um ciclo de leitura) | [09:09] Diego; [09:10] Marcos; [09:10] Larissa |
| Nenhum aviso perdido ou incoerente | Mudanças de status com webhook interessado e sem evento registrado, ou eventos de mudanças desfeitas | Zero | [09:40] Bruno; [09:41] Diego |
| Resistir a indisponibilidades do cliente | Janela coberta pelos reenvios automáticos | Até quase 15 horas (intervalos de 1m, 5m, 30m, 2h e 12h) | [09:17] Diego; [09:17] Marcos; [09:17] Larissa |
| Avisos confiáveis e seguros | Notificações assinadas e endereços cadastrados em https | 100% e 100% | [09:22] Sofia; [09:23] Sofia |
| Reprocessamento auditável | Replays com registro de quem executou | 100% | [09:36] Sofia |
| Não aumentar a operação | Componentes de infraestrutura novos | Zero | [09:07] Diego; [09:07] Larissa |
| Reduzir consultas periódicas dos clientes | Chamadas dos três clientes à listagem de pedidos | Hipótese HP3: queda após a adoção; meta numérica a definir por Marcos com a linha de base atual | Hipótese HP3 (não discutida) |
| Adoção pelos clientes que pediram | Clientes com ao menos um webhook ativo recebendo avisos em produção | Hipótese HP4: 3 de 3 (Atlas, MaxDistribuição, Nova Cargo) | Hipótese HP4 (não discutida) |
| Taxa de sucesso de entrega | Entregas confirmadas sobre tentativas, por cliente | Hipótese HP5: acompanhar sem meta nesta fase; serve de insumo para a decisão sobre rate limiting | Hipótese HP5; [FDD](FDD.md), seção 8 |

Meta quantitativa vinda da reunião: menos de 10 segundos ([09:02] Marcos), apoiada pelo ciclo de 2 segundos ([09:10] Larissa) e pela janela de reenvio de quase 15 horas ([09:17] Diego).

### Escopo

#### Incluso

- Aviso automático por webhook a cada mudança de status de pedido que um endpoint do cliente assina ([09:00] Marcos; [09:33] Marcos).
- Cadastro, listagem, edição (incluindo ativar e desativar), remoção de endpoints de webhook e troca de secret, pela API ([09:31] Marcos; [09:33] Bruno; [09:21] Sofia).
- Escolha, por endpoint, dos status de pedido que geram aviso ([09:33] Marcos).
- Assinatura de cada aviso com secret própria do endpoint e identificador único por evento ([09:22] Sofia; [09:25] Diego).
- Reenvio automático com intervalos crescentes e, esgotadas as tentativas, guarda do evento numa fila de falhas ([09:17] Larissa; [09:18] Diego).
- Histórico das entregas por endpoint ([09:34] Marcos).
- Reprocessamento manual de evento da fila de falhas por ADMIN, com registro de autoria ([09:35] Diego; [09:36] Sofia).
- Documentação no portal de desenvolvedor ([09:26] Marcos; [09:40] Marcos), como dependência organizacional.

#### Fora de escopo

| Item | Situação | Origem |
|---|---|---|
| Webhooks de entrada (clientes enviando para a plataforma) | Descartado: escopo só de saída | [09:02] Marcos; [09:03] Sofia |
| Aviso por email ao cliente quando o webhook dele falha | Adiado para a próxima fase, depois de medir o impacto | [09:37] Larissa; [09:38] Marcos |
| Painel visual para o cliente ver seus webhooks | Adiado ("agora não"); projeto separado do time de frontend | [09:40] Larissa |
| Rate limiting de envio por cliente | Em aberto: observar e decidir depois | [09:39] Diego; [09:39] Larissa |
| Vários processos de envio em paralelo | Adiado | [09:13] Diego |
| Arquivamento de eventos já entregues | Adiado: fora do escopo desta feature | [09:08] Diego |
| Endurecer as permissões de configuração de webhook | Adiado ("mais pra frente") | [09:37] Sofia |
| Itens do pedido no conteúdo do aviso | Descartado: o cliente consulta o pedido se quiser detalhes | [09:43] Diego; [09:44] Bruno |
| Garantia de entrega exatamente uma vez | Descartado: exigiria coordenação dos dois lados | [09:25] Diego |
| Envio do aviso dentro da própria mudança de status (síncrono) | Descartado | [09:04] Bruno; [09:06] Diego |
| Aviso na criação do pedido | Fora desta fase por Hipótese H10 do [FDD](FDD.md); confirmação pendente com Marcos | Hipótese H10 |
| Consulta da lista de eventos na fila de falhas | Não discutido; não entra nesta fase (Hipótese H32 do [FDD](FDD.md)) | Hipótese H32 |

### Requisitos funcionais

Contratos, códigos de erro e status de resposta de cada requisito estão no [FDD](FDD.md), seções 6 e 7.

**RF-001. Notificação de mudança de status**
- Descrição: quando o status de um pedido muda, a plataforma avisa cada endpoint ativo do cliente dono do pedido que assina o novo status.
- Fluxo principal: um usuário muda o status do pedido; na mesma operação, a plataforma registra um evento por endpoint interessado; o processo de envio coleta o evento em até 2 segundos e entrega ao endereço https do cliente.
- Fluxos alternativos e exceções:
  - Nenhum endpoint do cliente assina o novo status: nenhum evento é registrado ([09:34] Bruno).
  - Se o registro do evento falhar, a mudança de status inteira é desfeita; nunca há status alterado sem aviso ([09:40] Bruno).
  - Cliente lento ou fora do ar não afeta a mudança de status ([09:04] Bruno); a entrega segue o RF-010.
  - Criação do pedido não gera aviso nesta fase (Hipótese H10).
  - Ordem de entrega garantida só por pedido e com um único processo de envio; um evento em reenvio pode ser ultrapassado por outro posterior do mesmo pedido ([09:13] Larissa; Hipótese H2).
- Erros previstos: falha ao registrar o evento faz a mudança de status responder erro e ficar sem efeito; evento com conteúdo acima de 64KB não desfaz a mudança de status e vai direto para a fila de falhas, sem envio (Hipótese H9).
- Prioridade: Alta (Hipótese HP2).
- Origem: [09:00] Marcos; [09:06] Diego; [09:40] Bruno; [09:41] Diego.

**RF-002. Cadastro de endpoint de webhook**
- Descrição: um usuário autenticado cadastra, para um cliente, um endereço https e a lista de status que quer receber; a plataforma gera a secret e a devolve uma única vez, na criação.
- Fluxo principal: o usuário informa cliente, endereço e status; a plataforma valida, cria o endpoint ativo e devolve os dados com a secret.
- Fluxos alternativos e exceções:
  - O cliente é informado na requisição, não extraído do login ([09:32] Larissa); formato adotado na Hipótese H11.
  - A lista de status é comparada com o status de destino da mudança e não aceita PENDING (Hipótese H12).
- Erros previstos: endereço sem https recusado por validação ([09:23] Sofia); lista de status vazia ou inválida recusada; cliente inexistente; usuário não autenticado.
- Prioridade: Alta (Hipótese HP2).
- Origem: [09:31] Marcos; [09:21] Sofia; [09:23] Sofia; [09:32] Larissa.

**RF-003. Listagem de endpoints de um cliente**
- Descrição: um usuário autenticado lista os endpoints de webhook de um cliente.
- Fluxo principal: o usuário informa o cliente; a plataforma devolve a lista paginada dos endpoints não removidos.
- Fluxos alternativos e exceções:
  - A secret nunca aparece na listagem (Hipótese H20).
  - Cliente sem endpoints: lista vazia.
- Erros previstos: identificador de cliente inválido; cliente inexistente; usuário não autenticado.
- Prioridade: Média (Hipótese HP2).
- Origem: [09:33] Bruno.

**RF-004. Edição de endpoint**
- Descrição: um usuário autenticado altera o endereço, a lista de status ou o estado ativo de um endpoint.
- Fluxo principal: o usuário envia só o que muda; a plataforma valida com as mesmas regras do cadastro e grava.
- Fluxos alternativos e exceções:
  - Nova lista de status vale para mudanças posteriores, pois o filtro é aplicado no registro do evento ([09:34] Bruno).
  - Endpoint desativado deixa de receber avisos; eventos dele ainda pendentes vão para a fila de falhas e podem ser reprocessados após a reativação (Hipótese H14).
- Erros previstos: endereço sem https ou status inválido; endpoint inexistente ou removido; usuário não autenticado.
- Prioridade: Média (Hipótese HP2).
- Origem: [09:33] Bruno; [09:21] Bruno.

**RF-005. Remoção de endpoint**
- Descrição: um usuário autenticado remove um endpoint, que deixa de gerar avisos.
- Fluxo principal: o usuário pede a remoção; a plataforma marca o endpoint como removido, preservando o histórico (Hipótese H14).
- Fluxos alternativos e exceções:
  - Eventos já registrados para o endpoint vão para a fila de falhas quando o processo de envio os encontrar (Hipótese H14).
- Erros previstos: endpoint inexistente ou já removido; usuário não autenticado.
- Prioridade: Média (Hipótese HP2).
- Origem: [09:33] Bruno.

**RF-006. Filtro de eventos por endpoint**
- Descrição: cada endpoint recebe apenas as mudanças para os status que assinou, por exemplo só SHIPPED e DELIVERED.
- Fluxo principal: na mudança de status, só os endpoints que assinam o novo status recebem evento.
- Fluxos alternativos e exceções:
  - Nenhum endpoint do cliente assina o status: nenhum evento é registrado ([09:34] Bruno).
  - Cliente com vários endpoints: cada um recebe seu próprio evento, identificado pelo endpoint de origem ([09:44] Sofia; Hipótese H13).
- Erros previstos: lista de status inválida é recusada no cadastro ou na edição (RF-002, RF-004).
- Prioridade: Alta (Hipótese HP2).
- Origem: [09:33] Marcos; [09:34] Bruno; [09:34] Diego.

**RF-007. Troca (rotação) de secret**
- Descrição: o cliente pede uma nova secret para um endpoint; a antiga continua valendo por 24 horas em paralelo e depois deixa de valer.
- Fluxo principal: o usuário pede a rotação; a plataforma gera a nova secret, devolve-a uma única vez e informa até quando a antiga vale.
- Fluxos alternativos e exceções:
  - A janela de 24 horas começa no pedido de rotação; durante ela, cada aviso traz assinatura com as duas secrets (Hipótese H7).
  - Nova rotação dentro da janela substitui a anterior e reinicia a janela ([FDD](FDD.md), seção 6.1).
- Erros previstos: endpoint inexistente ou removido; usuário não autenticado.
- Prioridade: Alta (Hipótese HP2: resposta a vazamento, caso já ocorrido segundo [09:22] Diego).
- Origem: [09:21] Sofia; [09:22] Sofia; [09:22] Diego.

**RF-008. Assinatura e identificação de cada aviso**
- Descrição: todo aviso é assinado com HMAC-SHA256 usando a secret do endpoint e traz identificador único do evento, identificador do endpoint e horário do envio, para o cliente validar origem, integridade e repetição.
- Fluxo principal: o processo de envio assina o conteúdo gravado e envia com os identificadores; o cliente recalcula a assinatura e deduplica pelo identificador do evento.
- Fluxos alternativos e exceções:
  - O mesmo evento pode chegar mais de uma vez (at-least-once); o identificador é o mesmo em todas as tentativas e no reprocessamento ([09:24] Diego; Hipótese H5).
  - O que exatamente entra na assinatura segue a Hipótese H6, a confirmar na revisão de segurança ([09:46] Sofia).
- Erros previstos: assinatura que não confere no cliente indica adulteração ou secret errada; tratamento do lado do cliente, orientado pelo portal de desenvolvedor ([09:26] Marcos).
- Prioridade: Alta (Hipótese HP2).
- Origem: [09:20] Sofia; [09:22] Sofia; [09:25] Diego; [09:44] Diego; [09:44] Sofia.

**RF-009. Conteúdo enxuto e fiel ao momento da mudança**
- Descrição: o aviso traz identificação do evento e do pedido, status anterior e novo, cliente, horário e valor total, sem os itens do pedido, e reflete o pedido no momento da mudança.
- Fluxo principal: o conteúdo é montado e guardado no registro do evento; todas as tentativas enviam exatamente o mesmo conteúdo ([09:52] Larissa; [09:52] Bruno).
- Fluxos alternativos e exceções:
  - Cliente que precisa de detalhes consulta o pedido na API ([09:43] Diego).
  - Tipo único de evento nesta fase, mudança de status (Hipótese H29).
- Erros previstos: conteúdo acima de 64KB não é enviado nem truncado ([09:23] Sofia; [09:24] Larissa); vai para a fila de falhas sem desfazer a mudança de status (Hipótese H9).
- Prioridade: Alta (Hipótese HP2).
- Origem: [09:43] Diego; [09:44] Bruno; [09:52] Larissa; [09:52] Diego.

**RF-010. Reenvio automático e fila de falhas**
- Descrição: se o cliente não confirma o recebimento, a plataforma reenvia com intervalos de 1 minuto, 5 minutos, 30 minutos, 2 horas e 12 horas; esgotados, o evento vai para a fila de falhas com o motivo.
- Fluxo principal: envio falha; o evento é reagendado conforme os intervalos; ao fim da janela de quase 15 horas sem sucesso, é guardado na fila de falhas.
- Fluxos alternativos e exceções:
  - "5 tentativas" é lido como envio original mais 5 reenvios, 6 envios no total (Hipótese H3).
  - Só confirmação de sucesso (2xx) conta como entregue; demais respostas, erro de rede e timeout são falha (Hipótese H19).
  - Interrupção do processo de envio: o evento volta a ficar pendente e é reenviado (Hipótese H18).
- Erros previstos: cliente sem resposta em 10 segundos ([09:42] Diego); erro de rede; resposta de erro do cliente.
- Prioridade: Alta (Hipótese HP2).
- Origem: [09:15] Diego; [09:17] Diego; [09:17] Larissa; [09:18] Diego; [09:42] Diego.

**RF-011. Histórico de entregas**
- Descrição: o usuário consulta as últimas 100 tentativas de entrega de um endpoint, com sucesso ou falha, conteúdo enviado, resposta e tempo de resposta.
- Fluxo principal: o usuário informa o endpoint; a plataforma devolve as tentativas da mais recente para a mais antiga.
- Fluxos alternativos e exceções:
  - As 100 são por endpoint e cada tentativa conta como um item, sem paginação (Hipótese H15).
  - Endpoint sem entregas: lista vazia.
- Erros previstos: endpoint inexistente ou removido; usuário não autenticado.
- Prioridade: Média (Hipótese HP2).
- Origem: [09:34] Marcos; [09:35] Larissa.

**RF-012. Reprocessamento manual da fila de falhas**
- Descrição: um ADMIN recoloca um evento da fila de falhas para nova entrega, e a plataforma registra quem fez.
- Fluxo principal: o ADMIN indica o evento; a plataforma o devolve à fila de envio como pendente, com o mesmo identificador e um novo ciclo de tentativas, e registra a autoria para auditoria.
- Fluxos alternativos e exceções:
  - O identificador do evento é preservado para a deduplicação no cliente (Hipótese H5).
  - Um mesmo registro só pode ser reprocessado uma vez (Hipótese H27).
  - O ADMIN obtém o evento pelos registros de log ou por consulta, pois não há listagem da fila nesta fase (Hipótese H32).
- Erros previstos: usuário sem role ADMIN é recusado; evento inexistente; evento já reprocessado.
- Prioridade: Alta (Hipótese HP2).
- Origem: [09:18] Diego; [09:35] Diego; [09:36] Sofia; [09:36] Larissa.

### Requisitos não funcionais

| Categoria | Requisito | Meta ou norma | Origem |
|---|---|---|---|
| Performance | Latência de notificação | Abaixo de 10 s da mudança à confirmação do cliente, na primeira tentativa | [09:02] Marcos; Hipótese H1 |
| Performance | Coleta do evento | Até 2 s (ciclo de leitura) | [09:09] Diego; [09:10] Larissa |
| Performance | Tempo de espera pela resposta do cliente | 10 s; acima disso é falha e vai para reenvio | [09:42] Diego |
| Performance | Tamanho do aviso | Até 64KB (65.536 bytes do conteúdo, Hipótese H9); acima disso não envia nem trunca | [09:24] Diego; [09:24] Larissa |
| Performance | Impacto na mudança de status | Nenhuma chamada externa dentro da mudança de status; registro do evento só quando há endpoint interessado | [09:04] Bruno; [09:34] Bruno |
| Segurança e autorização | Assinatura | HMAC-SHA256 em 100% dos avisos | [09:20] Sofia; [09:22] Sofia |
| Segurança e autorização | Secret | Única por endpoint, gerada pela plataforma, mostrada só na criação e na troca, nunca em logs | [09:21] Sofia; [09:31] Marcos; Hipóteses H20 e H26 |
| Segurança e autorização | Rotação | Secret antiga válida por 24 h após a troca | [09:21] Sofia |
| Segurança e autorização | Transporte | Endereço obrigatoriamente https; http é recusado | [09:23] Sofia |
| Segurança e autorização | Reprocessamento | Só role ADMIN, com registro de quem executou | [09:36] Sofia; [09:36] Larissa |
| Segurança e autorização | Configuração | Qualquer role autenticada nesta fase; regra de quem gerencia qual cliente em aberto (Q2 do [RFC](RFC.md)) | [09:37] Sofia; [09:32] Larissa |
| Segurança e autorização | Revisão | Revisão de segurança de HMAC e geração de secret, com pelo menos 2 dias úteis antes do deploy | [09:46] Sofia |
| Confiabilidade | Atomicidade | Status e evento gravados juntos; falha no evento desfaz a mudança | [09:06] Diego; [09:40] Bruno |
| Confiabilidade | Garantia de entrega | At-least-once, com identificador estável para deduplicação | [09:24] Diego; [09:26] Larissa |
| Confiabilidade | Reenvio | 6 envios no total (Hipótese H3), janela de quase 15 h, depois fila de falhas | [09:17] Diego |
| Confiabilidade | Isolamento | Envio em processo separado da API, que sobrevive a reinícios da API | [09:11] Diego |
| Confiabilidade | Ordem | Por pedido e com um único processo de envio; sem ordem global | [09:12] Diego; [09:13] Larissa |
| Observabilidade | Auditoria | 100% dos reprocessamentos com autor registrado | [09:36] Sofia |
| Observabilidade | Logs | Logs estruturados no logger já usado no projeto, sem biblioteca nova | [09:29] Bruno; [09:30] Larissa |
| Observabilidade | Métricas e alertas | Derivadas de logs e consultas, com alerta para evento pendente há mais de 10 s, processo de envio parado há mais de 30 s e qualquer entrada nova na fila de falhas | Hipóteses H25 e H33 |
| Observabilidade | Rastreabilidade | O identificador do evento liga plataforma, histórico e cliente | Hipótese H25; [09:25] Diego |
| Compatibilidade | Infraestrutura | Zero componentes novos; MySQL existente | [09:07] Diego; [09:07] Larissa |
| Compatibilidade | Padrões do projeto | Mesmo padrão de módulos, erros, validação, logs e identificadores | [09:30] Larissa; [09:51] Larissa |
| Compatibilidade | Contratos existentes | Nenhum endpoint atual muda de formato nem de resposta | [FDD](FDD.md), seção 9 |

### Arquitetura e abordagem

A mudança de status grava o evento numa tabela de saída (outbox) no MySQL existente, na mesma transação ([09:08] Larissa).
Um processo de envio separado lê essa tabela a cada 2 segundos e entrega por HTTPS assinado ([09:10] Larissa; [09:11] Diego).
Falhas seguem reenvio com intervalos crescentes e, esgotadas, vão para uma fila de falhas com reprocessamento por ADMIN ([09:17] Larissa).
A configuração fica num módulo novo que segue os padrões do projeto ([09:30] Larissa).
Visão completa, diagrama e alternativas: [RFC](RFC.md); desenho detalhado: [FDD](FDD.md).

### Decisões e trade-offs

| Decisão | Justificativa | Trade-off | ADR |
|---|---|---|---|
| Registrar o evento numa outbox no MySQL, na mesma transação da mudança de status | Nenhum status sem aviso e nenhuma infraestrutura nova ([09:06] Diego; [09:07] Diego) | Mais carga numa operação já pesada; tabela que cresce | [ADR-001](adrs/ADR-001-padrao-outbox-no-mysql-na-transacao-de-status.md) |
| Processo de envio separado, lendo a cada 2 s | MySQL não avisa processos externos; envio não pode cair junto com a API ([09:09] Diego; [09:11] Diego) | Até 2 s de atraso e um processo a mais para operar | [ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md) |
| 5 reenvios (1m/5m/30m/2h/12h) e fila de falhas separada | Cobre indisponibilidades reais de horas e dá fim a todo evento ([09:16] Diego; [09:17] Larissa) | Avisos com até quase 15 h de atraso; eventos na fila dependem de ação manual | [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq-em-tabela-separada.md) |
| HMAC-SHA256 com secret por endpoint e rotação de 24 h | Padrão de mercado; vazamento afeta só um endpoint ([09:20] Sofia; [09:21] Sofia) | Gestão de secrets por endpoint e janela com duas secrets válidas | [ADR-004](adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md) |
| Entrega at-least-once com identificador único por evento | Simples e sem perda; padrão de mercado ([09:25] Diego) | Cliente precisa deduplicar ([09:25] Sofia) | [ADR-005](adrs/ADR-005-garantia-at-least-once-com-x-event-id.md) |
| Reuso dos padrões do projeto | Time pequeno, consistência ([09:30] Larissa) | Herda lacunas dos padrões atuais | [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md) |
| Conteúdo do aviso congelado no momento da mudança | O aviso reflete o pedido quando o status mudou ([09:52] Larissa) | Conteúdo guardado por evento | [ADR-007](adrs/ADR-007-snapshot-do-payload-na-insercao-da-outbox.md) |
| Pedidos aciona webhooks por um ponto de entrada único na transação | Menor acoplamento com atomicidade ([09:41] Bruno; [09:41] Diego) | Integração presa ao ORM atual | [ADR-008](adrs/ADR-008-integracao-orders-webhooks-por-funcao-na-transacao.md) |

### Dependências

**Técnicas**
- MySQL existente e fluxo atual de mudança de status de pedido ([09:07] Diego; [09:40] Bruno).
- Ambiente de execução capaz de manter um segundo processo (worker) em pé e reiniciá-lo em caso de queda ([09:11] Diego; [FDD](FDD.md), seção 11, RK3).
- Autenticação e controle de role ADMIN já existentes ([09:36] Larissa).
- Logger do projeto, com proteção ampliada para secrets (Hipótese H26).

**Organizacionais**
- Documentação no portal de desenvolvedor, com destaque para at-least-once e deduplicação, e guia de integração via API, a cargo de Marcos ([09:26] Marcos; [09:40] Marcos).
- Revisão de segurança da Sofia sobre HMAC e geração de secret, com pelo menos 2 dias úteis antes do deploy ([09:46] Sofia; [09:49] Sofia).
- Sessão de revisão do desenho com Bruno e Diego antes de começar a codar ([09:50] Larissa).
- Confirmação do prazo com a Atlas, a cargo de Marcos ([09:47] Marcos).
- Decisão sobre quem pode gerenciar webhooks de qual cliente (Q2 do [RFC](RFC.md)) antes do deploy (Hipótese HP6: recomendação deste PRD, alinhada ao RK5 do [FDD](FDD.md)).
- Confirmação por Marcos de que a criação do pedido não gera aviso (Hipótese H10).

**Externas**
- Clientes com endereço https próprio, que respondam em até 10 s ([09:23] Sofia; [09:42] Diego).
- Clientes que validem a assinatura e dedupliquem pelo identificador do evento ([09:20] Sofia; [09:25] Diego).

### Riscos e mitigação

**R1. Atraso na entrega e perda comercial da Atlas.**
- Probabilidade: média (Hipótese HP7). Impacto: alto ([09:00] Marcos).
- Mitigação:
  - Estimativa de três sprints com a revisão de segurança incluída ([09:47] Larissa).
  - Confirmação do prazo com a Atlas ([09:47] Marcos); o prazo citado oscilou entre "fim do trimestre" e "fim de novembro" ([09:00] Marcos; [09:45] Marcos) e a duração da sprint não foi informada.
  - Agendar a revisão da Sofia com antecedência ([09:49] Sofia).
- Contingência: entregar primeiro o núcleo (registro do evento, envio e cadastro), mantendo a revisão de segurança antes de qualquer deploy ([FDD](FDD.md), seção 11, RK10).

**R2. Usuário autenticado altera webhooks de outro cliente.**
- Probabilidade: alta (Hipótese HP7). Impacto: alto (avisos de um cliente redirecionados).
- Mitigação:
  - Registro de autoria em toda alteração de configuração (Hipótese H25).
  - Levar Q2 do [RFC](RFC.md) para decisão antes do deploy; endurecer permissões está adiado ([09:37] Sofia).
- Contingência: auditoria pelos registros, restauração do endereço anterior e troca de secret (RF-004, RF-007).

**R3. Cliente lento atrasa os avisos de todos.**
- Probabilidade: média (Hipótese HP7). Impacto: alto (meta de 10 s violada para todos os clientes).
- Mitigação:
  - Tempo máximo de 10 s por envio ([09:42] Diego).
  - Alertas de evento pendente há mais de 10 s (Hipótese H33).
- Contingência: desativar temporariamente o endpoint do cliente lento (RF-004) e levar à liderança a decisão sobre vários processos de envio, hoje adiada ([09:13] Diego).

**R4. Cliente processa o mesmo aviso duas vezes.**
- Probabilidade: média (Hipótese HP7). Impacto: médio.
- Mitigação:
  - Identificador estável por evento ([09:25] Diego; Hipótese H5).
  - Destaque no portal de desenvolvedor ([09:26] Marcos).
- Contingência: suporte ao cliente com o histórico de entregas (RF-011).

**R5. Secret de webhook exposta.**
- Probabilidade: média (Hipótese HP7; já ocorreu com cliente, [09:22] Diego). Impacto: alto.
- Mitigação:
  - Secret por endpoint ([09:21] Sofia).
  - Secret nunca em listagens nem em logs (Hipóteses H20 e H26).
  - Revisão de segurança ([09:46] Sofia).
- Contingência: troca imediata da secret, com 24 h para o cliente migrar (RF-007).

**R6. Aviso acima de 64KB não chega ao cliente.**
- Probabilidade: baixa ([09:24] Diego). Impacto: médio.
- Mitigação:
  - Registro de erro e alerta em qualquer entrada nova na fila de falhas (Hipóteses H9 e H33).
- Contingência: investigar a origem do conteúdo grande, que indica erro ([09:23] Sofia); o cliente obtém o status atual consultando o pedido ([09:43] Diego).

Hipótese HP7: as probabilidades não foram discutidas na reunião; seguem a avaliação do [FDD](FDD.md), seção 11, e, para R1, a incerteza do prazo.

### Critérios de aceitação

- [ ] Ao mudar o status de um pedido para um status assinado, o endpoint do cliente recebe o aviso em menos de 10 segundos, com o cliente respondendo normalmente.
- [ ] Mudança para status não assinado não gera aviso.
- [ ] Se o registro do evento falhar, o status do pedido não muda.
- [ ] Cliente fora do ar não impede nem atrasa a mudança de status.
- [ ] Endpoint com endereço http é recusado no cadastro e na edição.
- [ ] A secret aparece só na criação e na troca; nunca em listagens, histórico ou logs.
- [ ] O cliente valida a assinatura de todo aviso com a secret recebida; após uma troca, as duas secrets validam por 24 horas e depois só a nova.
- [ ] Todo aviso traz identificador do evento, do endpoint e horário do envio; o identificador do evento é o mesmo em todas as tentativas e no reprocessamento.
- [ ] Cliente indisponível recebe reenvios em 1m, 5m, 30m, 2h e 12h; sem sucesso, o evento vai para a fila de falhas.
- [ ] O histórico de um endpoint mostra no máximo as 100 tentativas mais recentes, com resultado, conteúdo, resposta e tempo.
- [ ] Só ADMIN reprocessa evento da fila de falhas, e o registro mostra quem fez; um mesmo registro não é reprocessado duas vezes.
- [ ] Endpoint desativado ou removido deixa de receber avisos.
- [ ] Aviso acima de 64KB não é enviado nem truncado, e a mudança de status acontece normalmente.
- [ ] Nenhum componente de infraestrutura novo foi adicionado.
- [ ] Revisão de segurança concluída pelo menos 2 dias úteis antes do deploy.
- [ ] Portal de desenvolvedor publicado com a garantia at-least-once e a orientação de deduplicação.

Critérios técnicos verificáveis: [FDD](FDD.md), seção 10 (C1 a C21).

### Estratégia de testes e validação

- Testes automatizados de unidade e integração, incluindo os endpoints de configuração, histórico e reprocessamento, e a integração com a mudança de status, conforme os critérios C1 a C21 do [FDD](FDD.md), seção 10.
- Cliente de teste que simula sucesso, lentidão (sem resposta em 10 s) e erro, para validar latência, reenvio, fila de falhas e assinatura ([FDD](FDD.md), critérios C6, C7, C9 e C11).
- Teste de atomicidade: falha forçada no registro do evento deixa o pedido sem alteração ([FDD](FDD.md), critério C2).
- Revisão de segurança da Sofia antes do deploy ([09:46] Sofia).
- Revisão do desenho com Bruno e Diego antes de codar, item a item das hipóteses ([09:50] Larissa; [FDD](FDD.md), RK11).
- Hipótese HP8: piloto com um dos três clientes antes de abrir para os demais, validando assinatura, deduplicação e a meta de 10 s em ambiente real. Não discutido na reunião.
- Validação pós-deploy pelos indicadores de latência, sucesso de entrega e fila de falhas ([FDD](FDD.md), seção 8), comparados com as metas da seção "Objetivos e métricas".
