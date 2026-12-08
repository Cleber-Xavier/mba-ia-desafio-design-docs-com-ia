### PRD: Order Management System, Sistema de Webhooks de Notificação de Pedidos

Versão: 1.0 | Data: 2026-12-08 | Responsável: Cleber Xavier

Origem: reunião técnica de quinta-feira (data não registrada na transcrição)

Documentos relacionados: [RFC](RFC.md), [FDD](FDD.md) e [ADRs](adrs/README.md) ([ADR-001](adrs/ADR-001-padrao-outbox-no-mysql-na-transacao-de-status.md) a [ADR-008](adrs/ADR-008-integracao-orders-webhooks-por-funcao-na-transacao.md)).

Convenções: falas da reunião aparecem como [hh:mm] Nome. Leituras adotadas onde a reunião não decidiu estão no FDD, seção 1.2. Hipóteses próprias deste PRD, de produto, aparecem como "Hipótese HPn".

### Resumo

Três clientes B2B pediram aviso de mudança de status dos pedidos, em vez de consultar a API repetidamente ([09:00] Marcos). A feature entrega esse aviso por webhook de saída, em menos de 10 segundos ([09:02] Marcos), assinado, com reenvio, histórico e reprocessamento por administrador, sem infraestrutura nova ([09:07] Diego).

### Contexto e problema

#### Problema e motivação

Atlas Comercial, MaxDistribuição e Nova Cargo consultam a API periodicamente para descobrir mudanças, o que é lento e caro; a Atlas pode migrar para um concorrente ([09:00] Marcos). "Tempo real" para eles é abaixo de 10 s ([09:02] Marcos), sem ordem global ([09:14] Marcos).

#### Público-alvo e cenários de uso

- Clientes B2B: recebem o aviso em https, validam a origem e descartam repetições ([09:20] Sofia; [09:25] Diego).
- Usuários que representam o cliente e operadores: configuram e consultam pela API ([09:32] Marcos; [09:37] Sofia).
- ADMIN: reprocessa eventos que esgotaram as tentativas ([09:36] Larissa).
- Hipótese HP1: o suporte usa o histórico de entregas.

#### Onde a feature será implantada

No Order Management System: o aviso nasce na mudança de status ([09:40] Bruno) e o envio roda em processo separado, no mesmo MySQL ([09:11] Diego).

#### Problemas priorizados (com impacto e prioridade)

| # | Problema | Impacto | Prioridade |
|---|---|---|---|
| P1 | Consulta repetida ([09:00] Marcos) | Risco de perder a Atlas | Alta |
| P2 | Aviso perdido ou incoerente ([09:40] Bruno) | Dado errado no cliente | Alta |
| P3 | Cliente lento travando pedidos ([09:04] Bruno) | Operação parada | Alta |
| P4 | Dados fora da infraestrutura ([09:19] Sofia) | Origem não verificável | Alta |
| P5 | Sem visibilidade das entregas ([09:34] Marcos) | Suporte difícil | Média |

Hipótese HP2: prioridades inferidas do resumo final ([09:48] Larissa); a reunião não as atribuiu.

### Objetivos e métricas

| Objetivo | Métrica | Meta | Origem |
|---|---|---|---|
| Notificar em "tempo real" | Mudança de status até confirmação do cliente, primeira tentativa | Abaixo de 10 s | [09:02] Marcos |
| Coletar rápido | Mudança de status até coleta | Até 2 s | [09:09] Diego; [09:10] Marcos; [09:10] Larissa |
| Nenhum aviso perdido | Status sem evento ou evento de mudança desfeita | Zero | [09:40] Bruno; [09:41] Diego |
| Resistir a indisponibilidade do cliente | Janela coberta pelos reenvios | Quase 15 h | [09:17] Diego; [09:17] Marcos; [09:17] Larissa |
| Avisos seguros | Avisos assinados; endereços em https | 100% e 100% | [09:22] Sofia; [09:23] Sofia |
| Reprocessamento auditável | Replays com autor registrado | 100% | [09:36] Sofia |
| Não aumentar a operação | Componentes de infraestrutura novos | Zero | [09:07] Diego; [09:07] Larissa |
| Reduzir consultas periódicas | Chamadas dos três clientes à listagem de pedidos | Queda; número a definir por Marcos | Hipótese HP3 |
| Adoção | Clientes com webhook ativo em produção | 3 de 3 | Hipótese HP4 |
| Saúde das entregas | Taxa de sucesso por cliente | Acompanhar, sem meta | Hipótese HP5 |

### Escopo

#### Incluso

- Aviso automático a cada mudança de status assinada pelo endpoint do cliente.
- Cadastro, listagem, edição, ativação, remoção de endpoints e troca de secret.
- Filtro de status por endpoint.
- Assinatura e identificador único por aviso.
- Reenvio automático e fila de falhas com reprocessamento por ADMIN.
- Histórico de entregas por endpoint.

#### Fora de escopo

| Item | Situação | Origem |
|---|---|---|
| Webhooks de entrada (cliente enviando para a plataforma) | Descartado | [09:02] Marcos; [09:03] Sofia |
| Itens do pedido no aviso | Descartado: o cliente consulta o pedido se quiser detalhes | [09:43] Diego; [09:44] Bruno |
| Aviso por email quando o webhook do cliente falha | Adiado para a próxima fase | [09:37] Larissa; [09:38] Marcos |
| Painel visual para o cliente | Adiado; projeto do time de frontend | [09:40] Larissa |
| Endurecer as permissões de configuração | Adiado | [09:37] Sofia |
| Limite de envio por cliente (rate limiting) | Em aberto: observar e decidir depois | [09:39] Diego; [09:39] Larissa |
| Aviso na criação do pedido | Em aberto: não discutido; confirmação com Marcos | Lacuna do [RFC](RFC.md), seção 5 |

### Requisitos funcionais

Contratos, códigos de erro e respostas: [FDD](FDD.md), seções 6 e 7.

**RF-001. Notificação de mudança de status**
- Descrição: cada endpoint ativo que assina o novo status recebe um aviso.
- Fluxo principal: o status muda; o evento é registrado junto e entregue.
- Exceções: sem endpoint interessado, nada é registrado; cliente fora do ar não afeta a mudança; sem ordem global.
- Erros previstos: se o registro do evento falhar, a mudança de status é desfeita.
- Prioridade: Alta (HP2).
- Origem: [09:00] Marcos; [09:04] Bruno; [09:06] Diego; [09:13] Larissa; [09:34] Bruno; [09:40] Bruno; [09:41] Diego.

**RF-002. Cadastro de endpoint**
- Descrição: cadastro de endereço https e status de interesse para um cliente; a plataforma gera a secret e a mostra uma vez.
- Fluxo principal: usuário informa cliente, endereço e status; o endpoint nasce ativo.
- Exceções: o cliente é informado na requisição, não vem do login.
- Erros previstos: endereço sem https; lista de status vazia ou inválida; cliente inexistente; usuário não autenticado.
- Prioridade: Alta (HP2).
- Origem: [09:21] Sofia; [09:23] Sofia; [09:31] Marcos; [09:32] Larissa.

**RF-003. Listagem de endpoints de um cliente**
- Descrição: lista os endpoints de um cliente, sem a secret.
- Fluxo principal: usuário informa o cliente e recebe a lista.
- Exceções: lista vazia se não houver endpoints.
- Erros previstos: cliente inexistente; usuário não autenticado.
- Prioridade: Média (HP2).
- Origem: [09:33] Bruno.

**RF-004. Edição e ativação de endpoint**
- Descrição: altera endereço, status de interesse ou estado ativo.
- Fluxo principal: usuário envia o que muda, com as regras do cadastro.
- Exceções: novos status valem para mudanças posteriores; endpoint desativado deixa de receber avisos.
- Erros previstos: endereço sem https; status inválido; endpoint inexistente.
- Prioridade: Média (HP2).
- Origem: [09:21] Bruno; [09:33] Bruno; [09:34] Bruno.

**RF-005. Remoção de endpoint**
- Descrição: remove um endpoint, que deixa de gerar avisos.
- Fluxo principal: usuário pede a remoção; o histórico fica preservado.
- Exceções: avisos pendentes do endpoint não são entregues.
- Erros previstos: endpoint inexistente ou já removido.
- Prioridade: Média (HP2).
- Origem: [09:33] Bruno.

**RF-006. Filtro de status por endpoint**
- Descrição: cada endpoint recebe só os status assinados, por exemplo SHIPPED e DELIVERED.
- Fluxo principal: só endpoints interessados recebem aviso.
- Exceções: vários endpoints recebem um aviso cada, identificado.
- Erros previstos: lista inválida é recusada no cadastro ou na edição.
- Prioridade: Alta (HP2).
- Origem: [09:33] Marcos; [09:34] Bruno; [09:34] Diego; [09:44] Sofia.

**RF-007. Troca de secret**
- Descrição: nova secret sob pedido; a antiga vale por mais 24 h.
- Fluxo principal: usuário pede a troca e recebe a nova secret uma vez.
- Exceções: nas 24 h, as duas secrets validam.
- Erros previstos: endpoint inexistente; usuário não autenticado.
- Prioridade: Alta (HP2; vazamento já ocorreu, [09:22] Diego).
- Origem: [09:21] Sofia; [09:22] Sofia; [09:22] Diego.

**RF-008. Aviso assinado e identificável**
- Descrição: aviso assinado com HMAC-SHA256, com identificador do evento e do endpoint.
- Fluxo principal: o cliente valida a assinatura e deduplica pelo identificador.
- Exceções: o aviso pode repetir (at-least-once), com o mesmo identificador.
- Erros previstos: assinatura inválida é rejeitada pelo cliente, conforme o portal.
- Prioridade: Alta (HP2).
- Origem: [09:20] Sofia; [09:22] Sofia; [09:24] Diego; [09:25] Diego; [09:26] Marcos; [09:44] Diego; [09:44] Sofia; [09:46] Sofia.

**RF-009. Conteúdo enxuto e fiel ao momento da mudança**
- Descrição: pedido, status anterior e novo, cliente, horário e valor total, sem itens, como no momento da mudança.
- Fluxo principal: todas as tentativas enviam o mesmo conteúdo.
- Exceções: detalhes são consultados no pedido.
- Erros previstos: conteúdo fora do limite não é enviado (ver requisitos não funcionais).
- Prioridade: Alta (HP2).
- Origem: [09:23] Sofia; [09:24] Larissa; [09:43] Diego; [09:44] Bruno; [09:52] Larissa; [09:52] Diego; [09:52] Bruno.

**RF-010. Reenvio automático e fila de falhas**
- Descrição: reenvio após 1m, 5m, 30m, 2h e 12h; esgotado, o evento vai para a fila de falhas com o motivo.
- Fluxo principal: envio falha e é reagendado; sem sucesso em quase 15 h, vai para a fila.
- Exceções: cliente que volta na janela recebe o aviso atrasado.
- Erros previstos: sem resposta em 10 s; erro de rede; resposta de erro do cliente.
- Prioridade: Alta (HP2).
- Origem: [09:15] Diego; [09:17] Diego; [09:17] Larissa; [09:18] Diego; [09:42] Diego.

**RF-011. Histórico de entregas**
- Descrição: últimas 100 entregas de um endpoint, com resultado, conteúdo, resposta e tempo.
- Fluxo principal: usuário informa o endpoint e recebe as entregas mais recentes.
- Exceções: lista vazia se não houver entregas.
- Erros previstos: endpoint inexistente; usuário não autenticado.
- Prioridade: Média (HP2).
- Origem: [09:34] Marcos; [09:35] Larissa.

**RF-012. Reprocessamento manual da fila de falhas**
- Descrição: ADMIN devolve um evento da fila de falhas para nova entrega, com autoria registrada.
- Fluxo principal: ADMIN indica o evento, que volta a pendente com o mesmo identificador.
- Exceções: o reprocessamento reinicia o ciclo de reenvios.
- Erros previstos: usuário sem role ADMIN; evento inexistente.
- Prioridade: Alta (HP2).
- Origem: [09:18] Diego; [09:35] Diego; [09:36] Sofia; [09:36] Larissa.

### Requisitos não funcionais

| Categoria | Requisito e meta | Origem |
|---|---|---|
| Performance | Aviso abaixo de 10 s; coleta até 2 s; espera de 10 s pela resposta; nenhuma chamada ao cliente dentro da mudança de status | [09:02] Marcos; [09:10] Larissa; [09:42] Diego; [09:04] Bruno |
| Performance | Aviso de até 64KB; acima disso não envia nem trunca | [09:24] Diego; [09:24] Larissa |
| Segurança e autorização | HMAC-SHA256 em 100% dos avisos; secret por endpoint, gerada pela plataforma, antiga válida 24 h após troca; só https | [09:22] Sofia; [09:21] Sofia; [09:31] Marcos; [09:23] Sofia |
| Segurança e autorização | Reprocessamento só ADMIN; configuração por qualquer role autenticada nesta fase; revisão de segurança 2 dias úteis antes do deploy | [09:36] Larissa; [09:37] Sofia; [09:46] Sofia |
| Confiabilidade | Status e evento gravados juntos; at-least-once; reenvios em quase 15 h; envio isolado da API; ordem só por pedido, com um processo de envio | [09:06] Diego; [09:26] Larissa; [09:17] Diego; [09:11] Diego; [09:12] Diego; [09:13] Larissa |
| Observabilidade | 100% dos reprocessamentos com autor; logs no logger existente; alertas de atraso e de fila de falhas ([FDD](FDD.md), seção 8) | [09:36] Sofia; [09:29] Bruno |
| Compatibilidade | Zero infraestrutura nova; ids UUID e padrões do projeto; contratos atuais inalterados ([FDD](FDD.md), seção 9) | [09:07] Diego; [09:30] Larissa; [09:51] Larissa |

### Arquitetura e abordagem

A mudança de status grava o evento numa tabela de saída (outbox) no MySQL, na mesma transação ([09:08] Diego; [09:08] Larissa).
Um processo separado lê essa tabela a cada 2 s e entrega por HTTPS assinado ([09:10] Larissa).
Falhas seguem reenvio e, esgotadas, vão para a fila de falhas ([09:17] Larissa).
Detalhes no [RFC](RFC.md) e no [FDD](FDD.md).

### Decisões e trade-offs

| Decisão | Justificativa | Trade-off | ADR |
|---|---|---|---|
| Outbox no MySQL, na transação do status | Nenhum status sem aviso ([09:06] Diego) | Mais carga na mudança | [ADR-001](adrs/ADR-001-padrao-outbox-no-mysql-na-transacao-de-status.md) |
| Envio separado, lendo a cada 2 s | Não cai com a API ([09:11] Diego) | Até 2 s de atraso | [ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md) |
| Reenvio 1m/5m/30m/2h/12h e fila de falhas | Cobre quedas de horas ([09:16] Diego) | Atraso de até 15 h; ação manual | [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq-em-tabela-separada.md) |
| HMAC-SHA256, secret por endpoint | Vazamento isolado ([09:21] Sofia) | Gestão de secrets | [ADR-004](adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md) |
| At-least-once com identificador por evento | Simples e sem perda ([09:25] Diego) | Cliente deduplica ([09:25] Sofia) | [ADR-005](adrs/ADR-005-garantia-at-least-once-com-x-event-id.md) |
| Reuso dos padrões do projeto | Time pequeno ([09:30] Larissa) | Herda lacunas atuais | [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md) |
| Conteúdo congelado na mudança | Aviso fiel ao momento ([09:52] Larissa) | Conteúdo guardado por evento | [ADR-007](adrs/ADR-007-snapshot-do-payload-na-insercao-da-outbox.md) |
| Ponto de entrada único pedidos-webhooks | Baixo acoplamento ([09:41] Bruno; [09:41] Diego) | Integração presa ao ORM | [ADR-008](adrs/ADR-008-integracao-orders-webhooks-por-funcao-na-transacao.md) |

### Dependências

- Técnicas: MySQL existente ([09:07] Diego); ambiente que mantenha o processo de envio em pé ([09:11] Diego; [09:11] Larissa); controle de role ADMIN existente ([09:36] Larissa).
- Organizacionais: portal de desenvolvedor com at-least-once e guia de integração, por Marcos ([09:26] Marcos; [09:40] Marcos); revisão de segurança da Sofia ([09:46] Sofia; [09:49] Sofia); revisão do desenho com Bruno e Diego ([09:50] Larissa); confirmação do prazo com a Atlas ([09:47] Marcos); Hipótese HP6: decidir antes do deploy quem gerencia webhooks de qual cliente (Q2 do [RFC](RFC.md)).
- Externas: clientes com endereço https que respondam em até 10 s, validem a assinatura e dedupliquem ([09:23] Sofia; [09:42] Diego; [09:25] Diego).

### Riscos e mitigação

Hipótese HP7: as probabilidades não foram discutidas; seguem o [FDD](FDD.md), seção 11.

**R1. Atraso na entrega e perda da Atlas.**
- Probabilidade: média. Impacto: alto ([09:00] Marcos).
- Mitigação:
  - Três sprints com revisão de segurança incluída ([09:47] Larissa).
  - Confirmar o prazo, citado como "fim do trimestre" e "fim de novembro" ([09:00] Marcos; [09:45] Marcos; [09:47] Marcos).
  - Agendar a revisão da Sofia ([09:49] Sofia).
- Contingência: entregar primeiro o núcleo (registro, envio e cadastro), sem pular a revisão.

**R2. Usuário autenticado altera webhooks de outro cliente.**
- Probabilidade: alta. Impacto: alto.
- Mitigação:
  - Registro de autoria em toda alteração de configuração ([FDD](FDD.md), seção 8, log webhook_config_changed).
  - Decidir Q2 do [RFC](RFC.md) antes do deploy; endurecer permissões está adiado ([09:37] Sofia).
- Contingência: auditoria, restauração do endereço e troca de secret.

**R3. Cliente lento atrasa os avisos de todos.**
- Probabilidade: média. Impacto: alto.
- Mitigação:
  - Espera máxima de 10 s por envio ([09:42] Diego).
  - Alerta de evento pendente acima de 10 s.
- Contingência: desativar o endpoint lento; reavaliar vários processos de envio, hoje adiados ([09:13] Diego).

**R4. Cliente processa o mesmo aviso duas vezes.**
- Probabilidade: média. Impacto: médio.
- Mitigação:
  - Identificador estável por evento ([09:25] Diego) e destaque no portal ([09:26] Marcos).
- Contingência: suporte com o histórico de entregas.

**R5. Secret exposta.**
- Probabilidade: média ([09:22] Diego). Impacto: alto.
- Mitigação:
  - Secret por endpoint ([09:21] Sofia), nunca exibida após criação ou troca.
  - Revisão de segurança ([09:46] Sofia).
- Contingência: troca imediata, com 24 h para o cliente migrar.

**R6. Aviso acima de 64KB não chega ao cliente.**
- Probabilidade: baixa ([09:24] Diego). Impacto: médio.
- Mitigação:
  - Alerta em qualquer entrada nova na fila de falhas.
- Contingência: investigar a causa, que indica erro ([09:23] Sofia); o cliente consulta o pedido ([09:43] Diego).

### Critérios de aceitação

- [ ] Status assinado chega ao cliente em menos de 10 s; status não assinado não gera aviso.
- [ ] Falha no registro do evento mantém o pedido inalterado; cliente fora do ar não afeta a mudança.
- [ ] Endereço http é recusado; a secret só aparece na criação e na troca.
- [ ] O cliente valida a assinatura; após a troca, as duas secrets valem por 24 h.
- [ ] O identificador do evento se repete nas tentativas e no reprocessamento.
- [ ] Reenvios em 1m, 5m, 30m, 2h e 12h; sem sucesso, o evento vai para a fila de falhas.
- [ ] Histórico com até 100 entregas por endpoint.
- [ ] Só ADMIN reprocessa, com autor registrado.
- [ ] Endpoint desativado ou removido não recebe avisos.
- [ ] Nenhuma infraestrutura nova; revisão de segurança 2 dias úteis antes do deploy; portal publicado.

Critérios técnicos: [FDD](FDD.md), seção 10.

### Estratégia de testes e validação

- Testes automatizados conforme os critérios técnicos do [FDD](FDD.md), seção 10.
- Cliente de teste simulando sucesso, lentidão e erro, para validar latência, reenvio, fila de falhas e assinatura.
- Revisão de segurança ([09:46] Sofia) e revisão do desenho com Bruno e Diego ([09:50] Larissa).
- Hipótese HP8: piloto com um dos três clientes antes de abrir para os demais.
- Pós-deploy: acompanhar latência, sucesso de entrega e fila de falhas contra as metas de "Objetivos e métricas".
