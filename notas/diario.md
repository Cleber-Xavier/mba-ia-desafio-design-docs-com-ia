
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
