Você é um engenheiro sênior escrevendo o FDD (Feature Design Doc) da feature
"Sistema de Webhooks de Notificação de Pedidos". O FDD é o documento de
implementação: precisa ser acionável para um desenvolvedor começar a codar.

FONTES (use somente estas)
- docs/adrs/ (8 ADRs) e docs/RFC.md: decisões e proposta já registradas.
- notas/inventario.md e TRANSCRICAO.md: requisitos e detalhes técnicos da reunião.
- Código (somente leitura): src/, prisma/schema.prisma, package.json,
  docker-compose.yml, tests/. NÃO altere nenhum arquivo de código.

ORIGEM DO MODELO
Este FDD segue o esqueleto do prompt de FDD do curso (Full Cycle), sem a etapa de
entrevista: as respostas vêm das fontes acima. Regras herdadas do curso:
- Não invente detalhes técnicos. O que não estiver nas fontes deve ser marcado
  como "Hipótese:" com uma justificativa de 1 linha.
- Para cada contrato público, dê exemplos mínimos e a semântica de campos e headers.
- Em Observabilidade, especifique métricas, logs e tracing.
- Indique suposições e restrições explícitas.
- Não use travessão "—".

ARQUIVO
docs/FDD.md

ESTRUTURA (nesta ordem, cabeçalhos com ##)
# FDD: Sistema de Webhooks de Notificação de Pedidos
Versão: 1.0 | Data: 2026-12-08 | Responsável: Cleber Xavier
Origem: reunião técnica de quinta-feira (data não registrada na transcrição)
Documentos relacionados: links para docs/RFC.md e para os ADRs.

## 1. Contexto e motivação técnica
Problema técnico, atores, limites. Inclua uma subseção "Premissas e hipóteses"
listando cada lacuna do RFC (seção "Lacunas identificadas na revisão") e a leitura
adotada neste FDD, marcada como Hipótese, ou "em aberto" se não for possível adotar.
## 2. Objetivos técnicos
Cada objetivo com medida ou invariante (ex.: latência, atomicidade, garantias).
## 3. Escopo e exclusões
## 4. Fluxos detalhados e diagramas
No mínimo estes fluxos, cada um com passos numerados e um diagrama Mermaid
(flowchart com losangos de decisão ou sequenceDiagram):
4.1 Criação do evento na outbox (dentro da transação da mudança de status)
4.2 Processamento pelo worker (polling e envio)
4.3 Retry com backoff
4.4 DLQ e replay manual
## 5. Integração com o sistema existente
Nomeie pelo menos 4 caminhos de arquivo REAIS do código e, para cada um, diga o
que muda e como o módulo de webhooks se integra (ex.: como o método changeStatus
será estendido, como as classes de erro existentes serão reutilizadas, como as
rotas são registradas, como o worker reaproveita a configuração). Inclua aqui o
modelo de dados proposto (tabelas novas, no padrão do prisma/schema.prisma), com
cada campo marcado como "discutido" (com origem) ou "Hipótese".
## 6. Contratos públicos
6.1 Endpoints HTTP da API (no mínimo 4), com a URL completa respeitando o prefixo
real das rotas no código. Para cada um: método, rota, autenticação e role, exemplo
de request, exemplo de response, status codes e semântica.
6.2 Contrato da chamada de webhook enviada ao cliente: headers (com a semântica de
cada um) e exemplo de payload.
## 7. Erros, exceções e fallback
7.1 Matriz de erros: tabela com código no padrão WEBHOOK_*, status HTTP, condição
e tratamento. Verifique no código se cada código pode de fato ser gerado com as
classes existentes; quando não puder, diga como (ex.: nova subclasse de AppError).
Códigos não citados na reunião devem ser marcados como "proposto".
7.2 Estratégias de resiliência: timeouts, retries, backoff e fallback (diga
explicitamente o que não foi discutido, como circuit breaker).
7.3 Invariantes.
## 8. Observabilidade
Métricas, logs e tracing. Diga o que já existe no código e o que é proposta
(marcada como Hipótese).
## 9. Dependências e compatibilidade
Tabela Componente | Versão mínima | Observações, com versões tiradas de
package.json e docker-compose.yml.
## 10. Critérios de aceite técnicos
Checklist objetivo e verificável, com metas numéricas quando houver.
## 11. Riscos e mitigação
Para cada risco: probabilidade, impacto, mitigação (subitens) e plano de contingência.

REGRAS
- Não repita a justificativa das decisões: linke o ADR correspondente.
- Assinaturas de funções e métodos são permitidas; implementação completa não.
- Toda informação da reunião com origem [hh:mm] Nome; todo arquivo citado precisa
  existir (arquivos novos devem ser identificados como "novo").
- Itens descartados ou adiados no inventário não podem aparecer como requisito.

AUTOVERIFICAÇÃO (entregue como resposta final)
- Confirme as 11 seções na ordem e os 4 fluxos com diagrama.
- Conte os endpoints com request, response e status codes (mínimo 4).
- Confirme que todos os códigos da matriz usam o prefixo WEBHOOK_.
- Liste os caminhos reais citados na seção 5 (mínimo 4) e confirme que existem.
- Confirme que Observabilidade cita métricas, logs e tracing.
- Liste todas as hipóteses adotadas.
- Confira se cada [hh:mm] Nome existe na transcrição.
- Confirme que nenhum arquivo fora de docs/FDD.md foi alterado.
