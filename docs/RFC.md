# RFC: Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
|---|---|
| Autor | Cleber Xavier |
| Status | Em revisão |
| Data | 2026-12-08 |
| Origem | Reunião técnica de quinta-feira, data não registrada na transcrição |
| Revisores | Larissa (Tech Lead), Marcos (Product Manager), Bruno (Engenheiro Pleno, time de Pedidos), Diego (Engenheiro Sênior, time de Plataforma), Sofia (Engenheira de Segurança) |

**Por que "Em revisão":** ao encerrar a reunião, Larissa disse que iria abrir o doc de design da feature e marcar uma sessão para Bruno e Diego revisarem com ela antes de começar a codar ([09:50] Larissa). A fala cita só Bruno e Diego como revisores do documento; Marcos e Sofia foram incluídos nesta circulação. A revisão que Sofia pediu na reunião é outra, a do código de segurança antes do deploy ([09:46] Sofia; [09:49] Sofia).

## 1. Resumo (TL;DR)

Três clientes B2B pediram para ser notificados quando o status dos seus pedidos muda ([09:00] Marcos). Propomos webhooks apenas de saída, com o padrão outbox no MySQL existente: o evento é gravado na mesma transação da mudança de status e um worker em processo separado o entrega por polling ([09:06] Diego; [09:08] Larissa; [09:11] Diego). Falhas têm retry com backoff e, esgotadas as tentativas, vão para uma DLQ com reprocessamento manual por ADMIN ([09:17] Larissa; [09:36] Larissa). As requisições são assinadas com HMAC-SHA256 e secret por endpoint ([09:22] Sofia), com garantia at-least-once e identificador único por evento para deduplicação ([09:26] Larissa). Ficam em aberto rate limiting, a identificação do cliente na configuração e o prazo.

## 2. Contexto e problema

Hoje Atlas Comercial, MaxDistribuição e Nova Cargo consultam a API de pedidos periodicamente, o que deixa a integração lenta e cara; a Atlas sinalizou que pode migrar para um concorrente ([09:00] Marcos). Para os clientes, "tempo real" é qualquer coisa abaixo de 10 segundos ([09:02] Marcos). O escopo é apenas outbound: a plataforma envia, os clientes recebem ([09:02] Marcos; [09:03] Sofia).

O problema técnico tem três partes:
- **Confiabilidade:** nunca pode haver mudança de status sem evento, nem evento de uma mudança desfeita ([09:40] Bruno; [09:41] Diego).
- **Isolamento:** a transação de mudança de status já é pesada e não pode depender de chamada HTTP; cliente lento ou fora do ar não pode travar nem desfazer mudanças ([09:04] Bruno).
- **Restrição de time:** o time é pequeno e não deve subir infraestrutura nova ([09:07] Larissa; [09:07] Diego).

## 3. Proposta técnica

A solução tem cinco blocos, cada um detalhado no ADR correspondente (seção 8):

1. **Registro do evento (outbox):** na mudança de status, o fluxo de pedidos grava o evento numa tabela de outbox no MySQL, na mesma transação. Se a gravação falhar, a mudança de status é desfeita ([09:40] Bruno). O conteúdo do evento é gravado pronto (snapshot) no momento da mudança ([09:52] Larissa; [09:52] Bruno). Pedidos aciona webhooks por um ponto de entrada único que recebe a transação corrente ([09:41] Bruno; [09:41] Diego). Só são gravados eventos que algum webhook do cliente quer receber ([09:34] Bruno; [09:34] Diego).
2. **Entrega (worker):** um processo separado da API, mesma stack e mesmo banco, lê a outbox por polling a cada 2 segundos e faz as chamadas HTTP ([09:09] Diego; [09:10] Larissa; [09:11] Diego). Nesta fase há um único worker ([09:12] Diego).
3. **Falhas:** backoff exponencial em 5 tentativas, janela de quase 15 horas, depois DLQ em tabela separada; replay manual restrito a ADMIN e registrado em log para auditoria ([09:17] Diego; [09:18] Diego; [09:36] Sofia).
4. **Segurança:** HMAC-SHA256 com secret única por endpoint, gerada pela plataforma, com rotação e 24 horas de convivência entre a secret antiga e a nova ([09:21] Sofia; [09:22] Sofia; [09:31] Marcos); URL obrigatoriamente https ([09:23] Sofia).
5. **Configuração:** módulo de webhooks no padrão dos demais domínios, para o cliente cadastrar endpoints, escolher os status de interesse e consultar o histórico de entregas ([09:27] Bruno; [09:31] Marcos; [09:34] Marcos).

```mermaid
flowchart LR
    A[Fluxo de mudança de status] -->|mesma transação| B[(Pedidos e histórico)]
    A -->|mesma transação| C[(Outbox)]
    G[(Configuração de webhooks)] -.->|filtro por status| A
    D[Worker separado] -->|polling| C
    D -->|HTTPS assinado| E[Endpoint do cliente]
    D -->|tentativas esgotadas| F[(DLQ)]
    H[Replay por ADMIN] --> F
    H -->|recoloca como pendente| C
```

## 4. Alternativas consideradas

| Alternativa | Trade-off que levou ao descarte | Origem |
|---|---|---|
| Disparo síncrono no serviço de pedidos | Simples, mas põe HTTP numa transação já pesada; cliente lento trava outras mudanças e cliente fora do ar forçaria rollback | [09:04] Bruno; [09:06] Diego |
| Fila em Redis Streams ou Redis Cluster | Mecanismo próprio de fila, mas exige subir e operar infraestrutura nova; overengineering para time pequeno | [09:07] Larissa; [09:07] Diego |
| Trigger do banco para worker reativo | Reação imediata, mas o MySQL não notifica processo externo e o aviso exigiria improviso; polling de 2s já atende | [09:09] Bruno; [09:09] Diego |
| Worker dentro da instância da API | Sem processo novo, mas se a API reinicia o worker para junto | [09:11] Diego |
| Retry indefinido / apenas 3 tentativas | Indefinido deixa evento pendurado para sempre; 3 tentativas cobrem cerca de 30 minutos e não cobrem indisponibilidades de 2h já vistas | [09:15] Diego; [09:16] Bruno; [09:16] Diego |
| DLQ como status de falha na própria outbox | Uma tabela a menos, mas a tabela separada deixa a outbox mais limpa e serve de evidência para debug e reprocessamento | [09:17] Larissa; [09:18] Diego |
| Secret global da plataforma | Uma só secret para gerir, mas se vaza uma, vaza tudo | [09:21] Sofia |
| Exactly-once | Dispensa deduplicação no cliente, mas exige coordenação dos dois lados e é muito mais complexo | [09:25] Diego |
| Guardar só a referência ao pedido e montar o conteúdo no envio | Linhas menores, mas o evento deixaria de refletir o estado da mudança que o gerou | [09:51] Bruno; [09:52] Larissa |

## 5. Questões em aberto

**Q1. Rate limiting de envio por cliente.** Diego perguntou se 50 mudanças em um minuto gerariam 50 chamadas ao cliente e pediu registro como ponto em aberto; ficou como "observar e decidir depois" ([09:38] Diego; [09:39] Diego; [09:39] Larissa). Falta para decidir: métrica de volume por cliente em produção e um critério de quando o volume vira problema.

**Q2. Como o cliente é identificado nas operações de configuração.** A proposta inicial de tirar o cliente do JWT foi descartada porque o JWT é do usuário operador ([09:31] Marcos; [09:32] Bruno); a identificação virá na requisição, "no body ou no path", sem escolha entre as duas ([09:32] Larissa). Com o CRUD aberto a qualquer role autenticada ([09:37] Sofia), isso define quem gerencia webhooks de qual cliente. Falta para decidir: a forma de identificação e a regra de autorização.

**Q3. Prazo de entrega.** O prazo da Atlas apareceu como "fim do trimestre" e depois como "fim de novembro" ([09:00] Marcos; [09:45] Marcos); a estimativa é de três sprints com a revisão de segurança no fim ([09:47] Larissa). Falta para decidir: a confirmação com a Atlas, que Marcos ficou de fazer ([09:47] Marcos), e a duração da sprint, que não foi informada.

### Lacunas identificadas na revisão (não discutidas na reunião)

- Escopo da meta de 10 segundos: até o cliente receber, até a primeira tentativa, ou também com retry (ADR-002).
- Ordem por pedido com retry: um evento em backoff pode ser ultrapassado por outro posterior do mesmo pedido (ADR-002, ADR-005).
- Se "5 tentativas" inclui o envio original, e qual o papel do status de falha da outbox ao lado da DLQ (ADR-003).
- Se o replay da DLQ mantém o identificador original do evento, de que depende a deduplicação no cliente (ADR-005).
- O que exatamente é assinado ("corpo do request" em [09:22] Sofia e "payload" em [09:48] Larissa) e quando começa a janela de 24h da rotação (ADR-004).
- Se o horário do evento e o horário do envio são o mesmo, e em que etapa o limite de 64KB gera erro (ADR-007).

## 6. Impacto e riscos

**Impacto no sistema existente.** A transação de mudança de status ganha uma escrita e uma consulta à configuração de webhooks, e uma falha na outbox passa a impedir a mudança (ADR-001, ADR-008). Entra um processo novo para operar (ADR-002) e o banco passa a guardar secrets de clientes (ADR-004).

**Riscos principais.**
- Carga extra numa transação crítica e crescimento contínuo da outbox, sem arquivamento nesta fase ([09:08] Diego).
- Secrets expostas em log: a proteção atual do logger não cobre secrets de webhook (ADR-004).
- Clientes que ignorem a deduplicação processam eventos repetidos; a mitigação depende do portal de desenvolvedor ([09:26] Marcos).
- A entrega depende da revisão de segurança da Sofia, com pelo menos dois dias úteis antes do deploy ([09:46] Sofia).
- As decisões de UUID e snapshot foram tomadas sem Marcos e Sofia ([09:51] Larissa; [09:52] Bruno).

**Limitações conhecidas.** Ordem garantida só por pedido e com um único worker ([09:13] Larissa); possíveis duplicatas (at-least-once, [09:24] Diego); entregas com até quase 15h de atraso e eventos na DLQ dependentes de ação manual ([09:17] Diego).

**Divergências entre reunião e código (registradas nos ADRs).**
- A transação não decrementa estoque sempre, como dito em [09:04] Bruno: o débito só ocorre numa transição e há reposição no cancelamento (ADR-001).
- O tratamento central de erros não cobre o worker e trata só parte dos erros do Prisma, ao contrário de [09:29] Bruno (ADR-006).
- A recusa de URL http por schema ([09:23] Sofia) sai com o código genérico de validação, não com o código do módulo citado em [09:28] Bruno (ADR-006).
- Não existe no código vínculo entre usuário e cliente que sustente "usuários que representam o cliente" ([09:32] Marcos) (ADR-006).
- Os logs do worker sairão com o mesmo identificador de serviço da API (ADR-006).

## 7. Fora de escopo

| Item | Situação | Origem |
|---|---|---|
| Webhooks de entrada (clientes enviando para a plataforma) | Fora de escopo | [09:02] Marcos; [09:03] Sofia |
| Aviso por email quando o webhook do cliente falha | Adiado para próxima fase, após medir impacto | [09:37] Larissa |
| Dashboard visual para o cliente | Fora de escopo; projeto separado do time de frontend | [09:40] Larissa |
| Múltiplos workers (particionar por pedido ou lock pessimista) | Adiado | [09:13] Diego |
| Arquivamento de eventos entregues | Fora do escopo da feature | [09:08] Diego |
| Endurecer as roles do CRUD de configuração | Adiado | [09:37] Sofia |
| Itens do pedido no conteúdo do evento | Descartado; o cliente consulta o pedido se quiser detalhes | [09:43] Diego |

## 8. Decisões relacionadas

- [ADR-001](adrs/ADR-001-padrao-outbox-no-mysql-na-transacao-de-status.md): outbox no MySQL existente, gravada na mesma transação da mudança de status.
- [ADR-002](adrs/ADR-002-worker-em-processo-separado-com-polling.md): worker único em processo separado, lendo a outbox por polling de 2 segundos.
- [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq-em-tabela-separada.md): 5 tentativas com backoff exponencial, DLQ em tabela separada e replay restrito a ADMIN.
- [ADR-004](adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md): HMAC-SHA256 com secret por endpoint e rotação com 24h de convivência.
- [ADR-005](adrs/ADR-005-garantia-at-least-once-com-x-event-id.md): garantia at-least-once com identificador único por evento para deduplicação no cliente.
- [ADR-006](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md): reuso dos padrões existentes de módulo, erros, log, validação, autorização e ids.
- [ADR-007](adrs/ADR-007-snapshot-do-payload-na-insercao-da-outbox.md): conteúdo do evento gravado pronto no momento da inserção na outbox.
- [ADR-008](adrs/ADR-008-integracao-orders-webhooks-por-funcao-na-transacao.md): integração entre pedidos e webhooks por ponto de entrada único que recebe a transação corrente.
