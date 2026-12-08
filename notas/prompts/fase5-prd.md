Você é um Product Manager escrevendo o PRD (Product Requirements Document) da feature
"Sistema de Webhooks de Notificação de Pedidos". O PRD é o documento de produto:
responde "por que e o quê", em linguagem de negócio, e consolida o que já foi
decidido. Não repete o detalhe técnico do RFC, dos ADRs nem do FDD: linka.

FONTES (use somente estas)
- notas/inventario.md e TRANSCRICAO.md: a reunião (fonte principal).
- docs/RFC.md, docs/FDD.md e docs/adrs/: decisões e desenho já registrados.
Não leia nem altere o código.

ORIGEM DO MODELO
Este PRD segue o esqueleto do prompt de PRD do curso (Full Cycle), sem a etapa de
entrevista: as respostas vêm das fontes. Regras herdadas do curso:
- Objetivos ligados a métrica e meta quantitativa.
- Requisitos funcionais com fluxo principal, fluxos alternativos e exceções,
  erros previstos e prioridade.
- Requisitos não funcionais com metas numéricas ou normas claras.
- Riscos com probabilidade, impacto, mitigação (subitens) e plano de contingência.
- O que não estiver nas fontes é marcado como "Hipótese:". Não invente.
- Não use travessão "—".

ARQUIVO
docs/PRD.md

ESTRUTURA (nesta ordem)
### PRD: Order Management System, Sistema de Webhooks de Notificação de Pedidos
Versão: 1.0 | Data: 2026-12-08 | Responsável: Cleber Xavier
Origem: reunião técnica de quinta-feira (data não registrada na transcrição)
Documentos relacionados: links para RFC.md, FDD.md e adrs/.

### Resumo
### Contexto e problema
#### Problema e motivação
#### Público-alvo e cenários de uso
#### Onde a feature será implantada
#### Problemas priorizados (com impacto e prioridade)
### Objetivos e métricas
Tabela Objetivo | Métrica | Meta | Origem. Pelo menos 1 meta quantitativa vinda da
reunião. Métricas não discutidas ficam marcadas como Hipótese.
### Escopo
#### Incluso
#### Fora de escopo
Pelo menos 2 itens descartados ou adiados na reunião, cada um com a situação
(descartado, adiado ou em aberto) e a origem [hh:mm] Nome.
### Requisitos funcionais
No mínimo 8, com ID RF-001, RF-002... Cada um: descrição, fluxo principal,
fluxos alternativos e exceções, erros previstos, prioridade (alta, média ou
baixa; marque como Hipótese se a reunião não definiu) e origem.
### Requisitos não funcionais
Performance, segurança e autorização, confiabilidade, observabilidade e
compatibilidade, com metas numéricas quando houver e origem.
### Arquitetura e abordagem
No máximo 6 linhas, com link para o RFC.
### Decisões e trade-offs
Uma entrada por decisão principal: decisão, justificativa, trade-off e link para
o ADR. Sem repetir o ADR.
### Dependências
Técnicas, organizacionais (ex.: documentação no portal de desenvolvedor, revisão
de segurança) e externas.
### Riscos e mitigação
No mínimo 2 riscos, cada um com probabilidade, impacto, mitigação em subitens e
plano de contingência.
### Critérios de aceitação
Checklist objetivo, em linguagem de produto.
### Estratégia de testes e validação

REGRAS
- Linguagem de produto: sem JSON, sem tabela de headers, sem colunas de banco.
  Pode citar a existência de endpoints e regras, linkando o FDD para o detalhe.
- Toda afirmação sobre a reunião com origem [hh:mm] Nome.
- Itens descartados ou adiados não podem aparecer como requisito.
- Coerência total com as hipóteses e decisões do FDD (ex.: H9, H10).

AUTOVERIFICAÇÃO (entregue como resposta final)
- Confirme todas as seções na ordem.
- Conte os requisitos funcionais (mínimo 8) e confirme que cada um tem fluxo,
  exceções, erros, prioridade e origem.
- Indique a meta quantitativa vinda da reunião.
- Liste os itens de "Fora de escopo" com origem (mínimo 2).
- Confirme que cada risco tem probabilidade, impacto e mitigação (mínimo 2).
- Liste as hipóteses adotadas e confirme coerência com o FDD.
- Confira se cada [hh:mm] Nome existe na transcrição e se os links funcionam.
