Você é o tech lead redigindo um RFC (Request for Comments) que será circulado
para revisão do time antes da implementação.

FONTES (use somente estas)
- docs/adrs/: os 8 ADRs com as decisões já registradas.
- notas/inventario.md: inventário da reunião, com origem [hh:mm] Nome em cada item.
- TRANSCRICAO.md: a reunião original, para confirmar falas.
Não leia nem altere o código (src/, prisma/, tests/).

PAPEL DO RFC (respeite a fronteira)
O RFC responde "o que propomos e por quê, e o que ainda está em aberto".
Fala em decisão e arquitetura, não em implementação. O detalhe de como construir
fica no FDD, que ainda será escrito.
PROIBIDO no RFC: lista de endpoints com payloads, exemplos JSON, tabela de headers,
códigos de erro WEBHOOK_*, colunas de tabelas, nomes de funções e arquivos novos.
Pode citar componentes em alto nível (ex.: "tabela de outbox", "worker separado").

ARQUIVO
docs/RFC.md

ESTRUTURA (nesta ordem)
# RFC: Sistema de Webhooks de Notificação de Pedidos
Metadados em tabela: Autor (Cleber Xavier), Status (Em revisão), Data (2026-12-08),
Origem (reunião técnica de quinta-feira, data não registrada na transcrição),
Revisores (Larissa, Marcos, Bruno, Diego, Sofia, com o papel de cada um).
Justifique o status "Em revisão" com a fala que prevê a revisão do documento.

## 1. Resumo (TL;DR)
5 a 8 linhas.
## 2. Contexto e problema
## 3. Proposta técnica
Visão geral da solução em alto nível. Pode ter um diagrama simples de fluxo em
Mermaid, só com componentes (sem campos, sem endpoints).
## 4. Alternativas consideradas
No mínimo 2 alternativas realmente discutidas e descartadas na reunião. Para cada
uma: o que era, o trade-off que levou ao descarte e a origem [hh:mm] Nome.
## 5. Questões em aberto
No mínimo 2 pontos levantados na reunião e não decididos ou adiados, cada um com
origem [hh:mm] Nome e o que falta para decidir.
Se houver pontos que NÃO foram discutidos na reunião, mas aparecem nos ADRs como
lacunas, coloque numa subseção separada: "Lacunas identificadas na revisão
(não discutidas na reunião)".
## 6. Impacto e riscos
Impacto no sistema existente em alto nível, riscos principais e limitações
conhecidas (inclua as divergências entre reunião e código registradas nos ADRs).
## 7. Fora de escopo
O que foi descartado ou adiado para fases futuras, com origem.
## 8. Decisões relacionadas
Lista com link relativo para cada ADR (ex.: [ADR-001](adrs/ADR-001-...md)) e uma
linha sobre o que ele decide.

REGRAS
- Tamanho: 2 a 4 páginas (cerca de 900 a 1.800 palavras).
- Não repita o conteúdo dos ADRs: resuma e linke.
- Toda afirmação sobre a reunião com origem [hh:mm] Nome.
- Não invente nada, não deduza datas, não use travessão "—".

AUTOVERIFICAÇÃO (entregue como resposta final)
- Contagem de palavras e confirmação das 8 seções e dos metadados.
- Alternativas: quantas, e se cada uma tem trade-off e origem.
- Questões em aberto: quantas vieram da reunião (com origem) e quantas são lacunas.
- Links: confirme que cada link de ADR aponta para um arquivo existente.
- Fronteira: liste qualquer trecho que possa ser detalhe de FDD e justifique ou remova.
- Confira se cada [hh:mm] Nome existe na transcrição.
