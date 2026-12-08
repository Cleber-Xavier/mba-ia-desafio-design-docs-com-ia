Você é um arquiteto de software registrando as decisões de uma reunião técnica
como ADRs (Architecture Decision Records) no formato MADR.

FONTES (use somente estas)
- notas/inventario.md: inventário revisado da reunião (decisões, descartes,
  restrições, ambiguidades), com origem [hh:mm] Nome em cada item.
- TRANSCRICAO.md: a reunião original. Use para confirmar falas e motivos.
- Código da aplicação (src/, prisma/schema.prisma, package.json): use para
  confirmar os padrões existentes citados na reunião. NÃO altere nenhum arquivo
  de código.

TAREFA
Escreva um ADR por decisão abaixo (todas fechadas na reunião):
1. Padrão Outbox no MySQL, na mesma transação da mudança de status
2. Worker em processo separado, lendo a outbox por polling
3. Política de retry com backoff e DLQ em tabela separada
4. Autenticação HMAC-SHA256 com secret por endpoint e rotação
5. Garantia at-least-once com X-Event-Id
6. Reuso dos padrões existentes do projeto
Se o inventário mostrar outra decisão arquitetural relevante (ex.: snapshot do
payload na inserção), você pode criar até 2 ADRs extras. Justifique a escolha na
autoverificação. Detalhes secundários (timeout, headers, formato do payload,
limite de tamanho) NÃO viram ADR; ficam para o FDD.

ARQUIVOS
- docs/adrs/ADR-NNN-titulo-em-kebab-case.md (NNN = 001, 002...)
- Atualize docs/adrs/README.md com um índice: número, título, status e link.

FORMATO DE CADA ADR (seguir exatamente)
# ADR-NNN: Título
**Status:** Aceito
**Data:** [data de hoje, AAAA-MM-DD]
**Origem da decisão:** reunião técnica de quinta-feira (data não registrada na transcrição)
**ADRs relacionados:** ADR-XXX (opcional)

## Contexto e Problema
## Fatores de Decisão
## Alternativas Consideradas
## Decisão
## Prós e Contras das Alternativas
## Consequências
### Positivas
### Negativas
## Referências

REGRAS
- Só essas seções, nessa ordem. Nenhum campo extra no cabeçalho.
- Alternativas Consideradas: no máximo 3, incluindo a escolhida. Pelo menos 1
  alternativa real discutida na reunião. Se usar uma alternativa não discutida,
  marque "(não discutida na reunião)".
- Consequências: deixe o trade-off explícito (o que se ganha e o que se paga).
- Referências: falas no formato [hh:mm] Nome e caminhos reais de arquivos do
  código (no máximo 5 arquivos por ADR). Todo caminho citado precisa existir.
- O ADR de reuso de padrões deve citar arquivos, classes ou funções reais do
  código. Verifique no código se cada padrão citado na reunião existe e funciona
  como os participantes descreveram; se houver divergência, registre-a em
  Consequências Negativas.
- Foque na decisão e no porquê. Proibido: trechos de código, detalhes de
  implementação (isso é do FDD) e sugestões futuras ("considerar X").
  Limitações conhecidas podem aparecer em Consequências.
- Ambiguidades do inventário: não resolva por conta própria. Registre a leitura
  adotada como "Hipótese:" ou deixe como ponto em aberto.
- Não invente nada. Não deduza datas. Não use travessão "—".
- Tamanho alvo: até 120 linhas por ADR.

AUTOVERIFICAÇÃO (faça antes de terminar e entregue como resposta final)
- Para cada ADR: confirme as 9 seções na ordem, o número de alternativas e se há
  pelo menos 1 alternativa discutida na reunião.
- Confira se cada [hh:mm] Nome existe na transcrição e se cada caminho de arquivo
  existe no repositório.
- Confira se nenhum item DESCARTADO ou ADIADO do inventário aparece como decisão.
- Liste as divergências encontradas entre a reunião e o código.
- Liste as hipóteses que você assumiu e os pontos que ficaram em aberto.
