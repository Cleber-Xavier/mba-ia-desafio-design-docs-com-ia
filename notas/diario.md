
# Diário de produção: Design Docs com IA

## Ferramentas
- Claude (chat com acesso à pasta do projeto): condução, revisão e gravação dos arquivos.
- Agente Claude sem contexto: execução dos prompts, para gerar o conteúdo do zero.
- Material do curso: prompts de PRD e FDD e regras MADR do plugin adrs-management.

## 06/12: Fase 1, inventário da transcrição

### Decisões de processo
- Execução dos prompts por um agente sem contexto, para a IA não ser influenciada pela análise prévia do desafio.
- Ajuste 1 no prompt: inclusão de uma seção de autoverificação no fim, seguindo a prática do professor nas aulas.
- A transcrição não informa a data da reunião (só "quinta-feira"). Nos documentos,
  a data do cabeçalho é a de produção do documento; a decisão é atribuída à
  "reunião técnica de quinta-feira (data não registrada)". Nenhuma data foi deduzida.

### Iteração 1
- Prompt: notas/prompts/fase1-inventario.md
- Resultado: notas/inventario-v1.md, com 70 itens (13 decisões, 15 RF, 10 RNF, 7 restrições, 15 descartados, 5 adiados, 5 em aberto).
- Pontos fortes: pegou a correção do customer_id ([09:31] Marcos × [09:32] Larissa), a ambiguidade das "5 tentativas" e o conflito WEBHOOK_SECRET_REQUIRED × secret gerada. Todas as 299 citações conferidas por script.
- Problemas encontrados na revisão:
  1. publishWebhookEvent classificado como EM_ABERTO, mas foi aprovado ([09:41] Diego). É DECISAO.
  2. Faltou o descarte "injetar o repository inteiro no OrderService" ([09:41]).
  3. RF-14 (documentar no portal) não é requisito do sistema; vai para Dependências.
  4. Faltou o descarte "enviar items no payload" ([09:43] Diego).
  5. A fala [09:50] da Larissa (abrir doc de design para revisão) foi ignorada, mas justifica o status do RFC.
  6. A contradição "uma hora de reunião" é ruído.
- Limite percebido: só com a transcrição, a IA não detecta conflitos com o código (ex.: User sem customerId no schema). Isso fica para as fases seguintes.

### Iteração 2
- Prompt: notas/prompts/fase1-correcao.md
- Objetivo: aplicar as 6 correções da revisão humana
- Resultado: notas/inventario.md versão 2, com 71 itens (14 decisões, 14 RF, 10 RNF,
  7 restrições, 17 descartados, 5 adiados, 4 em aberto), mais 1 dependência organizacional
  e 1 contexto de processo.
- Conferência: as 6 correções foram aplicadas; 312 citações validadas por script.

## 07/12: Fase 2, ADRs

### Iteração 1
- Prompt: notas/prompts/fase2-adrs.md
- Base: regras MADR do plugin adrs-management (adr-generator.md), títulos em português
  alinhados ao enunciado, regra da data e notas/inventario.md v2 como fonte.
  O agente recebeu também o código, só para leitura, para conferir os padrões citados.
- Resultado: 8 ADRs em docs/adrs/ (6 obrigatórios e 2 extras: snapshot do payload e
  integração por função que recebe a transação), com índice em docs/adrs/README.md.
  Commit "docs: adrs v1 (fase 2)".
- Pontos fortes: conferindo o código, o agente achou divergências que a reunião não viu
  (NotFoundError com código fixo NOT_FOUND, User sem vínculo com Customer, errorMiddleware
  que não cobre o worker) e levantou um ponto novo: o replay da DLQ mantém o mesmo X-Event-Id?
- Problemas encontrados na revisão:
  1. Divergência falsa no ADR-002: leu "Trigger no banco a gente até tem" ([09:09] Diego)
     como triggers do projeto, mas a fala se refere ao recurso do MySQL.
  2. Divergência que faltou no ADR-006: o https é validado no Zod ([09:23] Sofia), e o
     validate.middleware.ts transforma todo erro Zod em ValidationError com código fixo
     VALIDATION_ERROR. A recusa não sairia como WEBHOOK_INVALID_URL ([09:28] Bruno).
     O agente achou o caso do NotFoundError, mas não o mesmo caso no ValidationError.
- Escolha consciente: as alternativas do ADR-006 (id auto incremental, mesmo PrismaClient)
  são escolhas internas ao reuso, não alternativas a ele. Mantidas, porque atendem ao
  critério do enunciado (alternativas reais discutidas na reunião).

### Iteração 2
- Prompt: notas/prompts/fase2-correcao.md (enviado ao mesmo agente)
- Objetivo: aplicar as 2 correções da revisão humana.
- Resultado: só o ADR-002 e o ADR-006 mudaram. A divergência de trigger saiu e a do
  Zod entrou. No ADR-006, validate.middleware.ts entrou nas Referências no lugar de
  auth.middleware.ts, para manter o limite de 5 arquivos.
- Conferência: falas, caminhos, seções e ausência de travessão validados por script;
  nenhum arquivo de código alterado.

## 08/12: Fase 3, RFC

### Iteração 1
- Prompt: notas/prompts/fase3-rfc.md
- Base: estrutura do enunciado (o curso não tem template de RFC); fontes: 8 ADRs,
  inventário v2 e transcrição; sem acesso ao código. Regra principal: não descer ao
  nível do FDD (sem endpoints, JSON, headers ou códigos de erro).
- Resultado: docs/RFC.md com 1.886 palavras, 9 alternativas, 3 questões em aberto da
  reunião e 6 lacunas dos ADRs em subseção separada. Commit cc81e4e.
- Pontos fortes: status "Em revisão" justificado pela fala [09:50] da Larissa, separando
  a revisão do documento da revisão de segurança pedida pela Sofia; nenhum detalhe de FDD.
- Problemas encontrados na revisão:
  1. Acima do tamanho pedido: a tabela de alternativas repetia o que os ADRs já registram.
  2. Faltou uma lacuna que só o código mostra: o status PENDING é gravado na criação do
     pedido (order.service.ts, create), fora do changeStatus. Não se discutiu se a
     criação gera notificação. O agente não tinha o código, então não podia achar.

### Iteração 2
- Prompt: notas/prompts/fase3-correcao.md (enviado ao mesmo agente)
- Resultado: 5 alternativas de arquitetura na tabela e as demais remetidas aos ADRs
  002, 003 e 007; lacuna da criação do pedido incluída; cerca de 1.800 palavras.
- Observação: para cortar tamanho, o agente também enxugou frases fora do pedido
  (ex.: tirou "mesma stack" do worker). Conferido no diff, sem perda relevante.

### Ajuste manual
- Incluída nos metadados a linha "Redação: Cleber Xavier, a partir da reunião
  conduzida por Larissa (Tech Lead)", porque na transcrição quem fala em abrir o
  documento é a Larissa ([09:50]).

### Decisão consciente (levar para o README, seção "Iterações e ajustes")
- O RFC foi mantido com status "Em revisão", e não "Aceito": a transcrição só registra
  a intenção de revisão ([09:50] Larissa: abrir o doc de design e marcar sessão com
  Bruno e Diego), não a aprovação. Marcar como aprovado seria inventar um fato.
- Coerência com os ADRs: os ADRs estão "Aceito" porque as decisões foram fechadas na
  reunião (resumo confirmado em [09:49]); o RFC delibera a proposta consolidada e ainda
  tem 3 questões em aberto e 7 lacunas.
- O que faltaria para aprovar: a sessão de revisão, a resposta às questões em aberto
  (principalmente a Q2, identificação do cliente) e a decisão das lacunas que bloqueiam
  a implementação.

## 08/12: Fase 4, FDD

### Iteração 1
- Prompt: notas/prompts/fase4-fdd.md
- Base: "Prompt para geração de um FDD" do professor (esqueleto de 10 seções e regras),
  sem a etapa de entrevista (respostas vindas das fontes), mais a seção obrigatória
  "Integração com o sistema existente" (seção 5) e uma subseção de hipóteses para as
  lacunas do RFC.
- Fontes: 8 ADRs, RFC, inventário v2, transcrição e código (somente leitura).
- Resultado: docs/FDD.md com 11 seções, 4 fluxos com Mermaid, 7 endpoints com prefixo
  /api/v1, matriz com 11 códigos WEBHOOK_* (3 citados, 8 propostos), 13 arquivos reais
  na integração e 34 hipóteses explícitas. Commit adb68dd.
- Pontos fortes: percebeu o prefixo /api/v1 (a reunião nunca citou); a matriz diz se
  cada código pode ser gerado com as classes existentes (WEBHOOK_INVALID_URL marcado
  como "não emitido nesta versão" por causa do Zod); nenhum item descartado virou requisito.
- Problemas encontrados na revisão:
  1. H9: o agente decidiu que payload acima de 64KB desfaz a mudança de status do pedido.
     A reunião só diz "erro caso ultrapasse" ([09:24] Larissa). É decisão de negócio,
     não da IA.
  2. src/worker.ts citado sem a marca "(novo)" na H30 (critério do enunciado: nenhum
     arquivo citado pode ser inexistente).
  3. Títulos repetidos na seção 1 ("Premissas" e "Premissas e hipóteses").

### Decisão do maestro
- H9, opção B: a mudança de status não é desfeita; o evento vai direto para a DLQ com
  motivo WEBHOOK_PAYLOAD_TOO_LARGE. É mais coerente, porque a notificação não pode travar
  a operação do pedido ([09:04] Bruno), e o ADMIN pode atuar depois pela DLQ.

### Iteração 2
- Prompt: notas/prompts/fase4-correcao.md (enviado ao mesmo agente)
- Resultado: H9 trocada e propagada (fluxos 4.1 e 4.2, diagrama, matriz, invariantes,
  logs, critério C5 e risco novo RK12); "(novo)" em todas as menções a arquivos novos;
  títulos renomeados.
- Observação: o agente acrescentou por coerência a checagem de tamanho no worker, para
  que um replay da DLQ não envie corpo acima de 64KB. Mudança aceita.
- Conferência: falas, links, arquivos novos marcados e ausência de travessão validados
  por script; nenhum arquivo de código alterado.

## 08/12: Fase 5, PRD

### Iteração 1
- Prompt: notas/prompts/fase5-prd.md
- Base: "Prompt de Entrevista para Gerar PRD" do professor (esqueleto e regras de coleta),
  sem a etapa de entrevista; subtítulos alinhados às seções exigidas pelo enunciado;
  riscos no formato do prompt (com probabilidade), não no do exemplo do curso.
- Resultado: docs/PRD.md com 12 RFs, 6 riscos, 12 itens fora de escopo, meta "< 10 s"
  ([09:02] Marcos). Coerente com as decisões do FDD (H9 opção B, H10). Commit ae5283e.
- Problemas encontrados na revisão:
  1. Referência cruzada errada: o risco R2 citava a hipótese H25 (métricas) para
     "registro de autoria", que está no FDD seção 8 (log webhook_config_changed).
  2. Tamanho: 5.299 palavras, contra 1.130 e 1.859 dos exemplos do professor. O PRD
     repetia detalhe técnico do FDD (exceções nos RFs, 75 menções a hipóteses) e
     alternativas técnicas do RFC no "Fora de escopo".

### Decisão do maestro
- Documentos extensos, repetitivos ou com informação desconexa prejudicam o pacote.
  Meta de cerca de 2.500 palavras para o PRD: cada documento na sua altura, sem
  repetir os outros.

### Iteração 2
- Prompt: notas/prompts/fase5-correcao.md (enviado ao mesmo agente)
- Resultado: cerca de 2.600 palavras; R2 corrigido (nenhuma outra referência errada
  entre as 39 conferidas); referências H1 a H34 trocadas por uma nota única que remete
  ao FDD, seção 1.2; "Fora de escopo" só com escopo de produto.
- Conferência: as 77 origens distintas da v1 continuam na v2; 12 RFs, 6 riscos e meta
  quantitativa mantidos; links e citações validados por script.

## 08/12: Fase 6, Tracker

### Iteração 1 (aceita sem correção)
- Prompt: notas/prompts/fase6-tracker.md
- Base: formato obrigatório do enunciado (o curso não tem template de tracker).
  Fonte só TRANSCRICAO ou CODIGO; uma fala ou um arquivo por linha; itens sem origem
  numa seção separada, sem forçar origem; arquivos "(novo)" não valem como CODIGO.
- Resultado: 205 itens identificáveis (PRD 59, RFC 36, ADRs 8, FDD 102), 198 linhas.
  Cobertura 96,6%, TRANSCRICAO 83,3%, CODIGO 33 linhas (metas: 80%, 70% e 5).
- Conferência independente: script próprio do revisor recalculou as 3 metas, validou
  falas, falantes, caminhos e IDs únicos; amostragem de 10 linhas confirmou que as falas
  sustentam os itens.
- 7 itens sem origem direta (ex.: meta de adoção 3 de 3, "só 2xx é sucesso", falta de
  listagem da DLQ): ficaram fora da tabela, com o motivo. É o tracker cumprindo o papel
  de detector de alucinação descrito no enunciado.
- Sem Iteração 2: nenhum problema encontrado que justificasse correção.

### Decisão do maestro
- FDD mantido como está (cerca de 9.600 palavras e 34 hipóteses), sem iteração de
  concisão: o enunciado define o FDD como o documento profundo do pacote e ele atende a
  todos os critérios. Mexer nele exigiria refazer o Tracker, com risco de quebrar a
  coerência entre os documentos.

  ## 08/12: Fase 7, README e revisão final
- Prompt: notas/prompts/fase7-readme.md (agente sem contexto, fonte = diário e prompts).
- Resultado: README com as 6 seções obrigatórias; 2 prompts copiados verbatim
  (conferidos por script); 5 iterações concretas e 7 decisões conscientes.
- Revisão final: script único com a checklist do enunciado sobre todos os documentos.
  Achou 1 problema: src/worker.ts sem "(novo)" numa linha do Tracker (FDD-INT-11).
  Corrigido manualmente. Todos os critérios atendidos.
