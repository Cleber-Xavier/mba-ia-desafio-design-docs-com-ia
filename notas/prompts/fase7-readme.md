Você vai escrever o README.md da raiz do repositório, documentando o PROCESSO de
produção do pacote de design docs. O conteúdo atual (o enunciado do desafio) será
substituído.

FONTES (use somente estas)
- notas/diario.md: o registro de cada fase, iteração e decisão (fonte principal).
- notas/prompts/: os prompts usados, um arquivo por prompt.
- docs/: os documentos entregues (só para a seção "Como navegar" e números).
- README.md atual: só para o título do desafio e o link do repositório base.

ESTRUTURA OBRIGATÓRIA (nesta ordem)
# Design Docs Gerados por IA: Sistema de Webhooks de Notificação de Pedidos
Uma linha com o link para o enunciado original:
https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia

## Sobre o desafio
1 a 2 parágrafos, em primeira pessoa (eu, Cleber), descrevendo a tarefa.
## Ferramentas de IA utilizadas
Lista com o papel de cada uma.
## Workflow adotado
Ordem de produção dos documentos e como a interação com a IA foi organizada
(papel de maestro, agente sem contexto, revisão, iteração, diário, commits).
Pode ter um diagrama Mermaid simples do ciclo.
## Prompts customizados
Pelo menos 2 prompts em blocos de código, copiados EXATAMENTE dos arquivos de
notas/prompts/. Use o prompt da Fase 1 (fase1-inventario.md) e o prompt de
correção da Fase 4 (fase4-correcao.md). Antes de cada um, 2 linhas explicando o
objetivo e o que foi adaptado do material do curso. Depois, uma lista com link
para todos os demais prompts.
## Iterações e ajustes
Os principais momentos em que a IA errou ou foi superficial e como foi corrigido,
com exemplos concretos (o que a IA fez, o que estava errado, o que mudou). Inclua
as decisões conscientes registradas no diário (ex.: RFC mantido "Em revisão",
H9 do FDD, PRD enxugado, FDD mantido, Tracker aceito sem correção). Informe o
número de iterações principais por documento numa tabela.
## Como navegar a entrega
Caminho de cada arquivo entregue e ordem sugerida de leitura, com 1 linha sobre o
papel de cada documento.

REGRAS
- Não invente nada que não esteja no diário ou nos prompts.
- Números (palavras, itens, porcentagens, commits) exatamente como no diário.
- Tamanho alvo: até 1.800 palavras, sem contar os blocos de código dos prompts.
- Não use travessão "—".

AUTOVERIFICAÇÃO (entregue como resposta final)
- Confirme as 6 seções obrigatórias na ordem.
- Confirme que os 2 prompts em bloco de código são idênticos aos arquivos (compare
  por script).
- Conte as iterações ou ajustes concretos descritos (mínimo 2).
- Confira que todos os links e caminhos citados existem.
- Informe a contagem de palavras sem os blocos de código.
