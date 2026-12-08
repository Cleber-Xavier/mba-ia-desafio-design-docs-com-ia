Você é responsável pela rastreabilidade do pacote de design docs da feature
"Sistema de Webhooks de Notificação de Pedidos". Sua tarefa é montar o tracker que
liga cada item dos documentos à sua origem na transcrição ou no código.

FONTES
- Documentos a rastrear: docs/PRD.md, docs/RFC.md, docs/FDD.md e docs/adrs/ADR-*.md.
- Origens válidas: TRANSCRICAO.md e o código (src/, prisma/, package.json,
  docker-compose.yml, tests/). Somente leitura.
- notas/inventario.md pode ajudar a achar a fala certa, mas NÃO é origem válida.

ARQUIVO
docs/TRACKER.md

FORMATO OBRIGATÓRIO (tabela markdown, exatamente estas colunas)
| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
- ID único, com prefixo do documento e do tipo. Ex.: PRD-RF-001, PRD-OBJ-01,
  RFC-ALT-02, RFC-QA-01, FDD-CONTRATO-03, FDD-ERRO-02, FDD-INT-04, ADR-002.
- Documento: caminho do arquivo (docs/PRD.md, docs/adrs/ADR-002-...md).
- Tipo: Requisito Funcional, Requisito Não Funcional, Objetivo, Decisão,
  Alternativa Descartada, Restrição, Trade-off, Fora de Escopo, Questão em Aberto,
  Risco, Dependência, Contrato, Erro, Integração, Hipótese.
- Conteúdo: uma linha.
- Fonte: exatamente TRANSCRICAO ou CODIGO.
- Localização: para TRANSCRICAO, UMA fala no formato [hh:mm] Nome (a principal);
  para CODIGO, UM caminho de arquivo real existente.

O QUE RASTREAR (itens identificáveis)
- PRD: requisitos funcionais, requisitos não funcionais, objetivos, itens de fora
  de escopo, riscos, dependências e decisões.
- RFC: alternativas, questões em aberto e itens de impacto e riscos.
- ADRs: uma linha por decisão (ID = ADR-NNN).
- FDD: fluxos, endpoints, códigos de erro, invariantes, itens da integração com o
  código, objetivos técnicos e hipóteses.
Item que aparece em mais de um documento ganha uma linha por documento.

REGRAS
- Não invente origem. Se um item não tem fala nem arquivo que o sustente, NÃO
  entra na tabela: liste-o numa seção separada "Itens sem origem direta", com o
  motivo (ex.: hipótese de implementação sem base na reunião).
- Hipótese só entra na tabela se houver fala ou arquivo que a motivou.
- Arquivo marcado como (novo) nos documentos não existe: não pode ser
  Localização de CODIGO.
- Não use travessão "—".

METAS (do enunciado)
- Pelo menos 80% dos itens identificáveis com linha na tabela.
- Pelo menos 70% das linhas com Fonte = TRANSCRICAO e timestamp válido.
- Pelo menos 5 linhas com Fonte = CODIGO e caminho real.

RESUMO NO TOPO DO ARQUIVO
Antes da tabela, uma seção "Cobertura" com: total de itens identificáveis por
documento, linhas na tabela, % de cobertura, % de linhas TRANSCRICAO, número de
linhas CODIGO e número de itens sem origem direta. Explique em 2 linhas como os
itens identificáveis foram contados.

AUTOVERIFICAÇÃO (entregue como resposta final)
- Calcule as 3 metas por script e mostre os números.
- Confira por script que cada [hh:mm] Nome existe na transcrição com esse falante
  e que cada caminho de CODIGO existe.
- Confira se cada ID é único.
- Liste os itens sem origem direta.
- Confirme que nenhum arquivo fora de docs/TRACKER.md foi alterado.
