# Design Docs Gerados por IA: Sistema de Webhooks de Notificação de Pedidos

Enunciado original e repositório base: https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia

## Sobre o desafio

O ponto de partida foi a transcrição de uma reunião técnica (`TRANSCRICAO.md`, no formato `[hh:mm] Nome: fala`) que definiu a feature "Sistema de Webhooks de Notificação de Pedidos" de um Order Management System, e o código da aplicação existente. Minha tarefa foi transformar essas duas fontes num pacote de design docs: PRD, RFC, FDD, ADRs, Tracker de rastreabilidade e este README, usando o código só para leitura, sem alterar nenhum arquivo dele.

Eu, Cleber, usei a IA como ferramenta principal e fiquei no papel de maestro: escrevi os prompts, revisei cada entrega, decidi o que a IA não podia decidir e pedi correções. A regra que guiou tudo foi não inventar: nada nos documentos sem origem identificável na reunião ou no código.

## Ferramentas de IA utilizadas

- **Claude (chat com acesso à pasta do projeto):** condução do processo, revisão das entregas e gravação dos arquivos.
- **Agente Claude sem contexto:** execução dos prompts, gerando o conteúdo do zero.
- **Material do curso:** prompts de PRD e FDD do professor e regras MADR do plugin adrs-management (`adr-generator.md`), usados como base e adaptados ao desafio.

## Workflow adotado

Ordem de produção:

1. **Fase 1, inventário da transcrição** (`notas/inventario.md`): cada informação da reunião classificada (decisão, RF, RNF, restrição, descartado, adiado, em aberto) com origem `[hh:mm] Nome`; base de todos os documentos.
2. **Fase 2, ADRs**: uma decisão fechada na reunião por arquivo, no formato MADR.
3. **Fase 3, RFC**: a proposta consolidada em cima dos ADRs, com alternativas e questões em aberto.
4. **Fase 4, FDD**: o detalhe de implementação, com a integração ao código existente.
5. **Fase 5, PRD**: a consolidação de produto, em cima do que já estava decidido.
6. **Fase 6, Tracker**: a varredura dos documentos prontos, ligando cada item à origem.
7. **Fase 7, README**: este documento, escrito a partir do diário.

Como organizei a interação com a IA:

- **Papel de maestro:** defini, por fase, o produto, as fontes permitidas e as fronteiras (ex.: RFC sem endpoints, JSON e códigos `WEBHOOK_*`).
- **Agente sem contexto:** executou os prompts de geração, sem herdar minhas conclusões; as correções foram ao mesmo agente.
- **Autoverificação:** todo prompt termina com uma, seguindo a prática do professor.
- **Revisão e iteração:** revisei cada entrega contra a transcrição e o código e escrevi um prompt de correção específico. Falas `[hh:mm] Nome`, caminhos de arquivo, links, seções e ausência de travessão foram conferidos por script.
- **Diário:** `notas/diario.md` registra cada iteração, problema e decisão; é a fonte deste README.
- **Commits:** as versões foram registradas em commits (ex.: "docs: adrs v1 (fase 2)", cc81e4e do RFC, adb68dd do FDD, ae5283e do PRD).

```mermaid
flowchart LR
    A[Prompt de geração] --> B[Agente sem contexto]
    B --> C[Autoverificação do agente]
    C --> D[Revisão humana e scripts]
    D -->|problemas| E[Prompt de correção]
    E --> B
    D -->|aprovado| F[Registro no diário e commit]
    F --> G[Próxima fase]
```

### Verificação final

Antes da entrega, conferi o pacote inteiro contra a checklist do enunciado:

- **Código intocado:** `git --no-pager diff --stat e7f6311 -- src prisma tests` (comparação com o commit de origem do fork) não retorna nenhuma alteração. Todas as mudanças estão em `docs/`, `notas/` e neste README.
- **Por script, em todos os documentos:** seções obrigatórias presentes; toda fala `[hh:mm] Nome` existe na transcrição com esse falante; todo link aponta para um arquivo existente; todo arquivo de código citado existe ou está marcado como "(novo)"; nenhum travessão. Essa varredura achou um último problema, `src/worker.ts` sem "(novo)" numa linha do Tracker, corrigido antes do envio.

## Prompts customizados

Todos estão em `notas/prompts/`. Dois deles, copiados exatamente:

### Prompt da Fase 1: inventário da transcrição

Objetivo: extrair da transcrição um inventário classificado, com origem em cada item, separando o que foi descartado ou adiado.
Adaptação: o ajuste em relação ao material do curso foi a inclusão de uma seção de autoverificação no fim, seguindo a prática do professor nas aulas.

```text
Você é um analista de requisitos revisando a gravação de uma reunião técnica.

CONTEXTO
- O arquivo TRANSCRICAO.md contém a reunião (formato "[hh:mm] Nome: fala") que definiu
  a feature "Sistema de Webhooks de Notificação de Pedidos" de um Order Management System.
- Esse inventário será a base de um PRD, um RFC, um FDD, ADRs e um tracker de
  rastreabilidade. Tudo precisa ter origem identificável.

TAREFA
Leia a transcrição inteira e classifique CADA informação relevante em UMA categoria:
- DECISAO: escolha técnica fechada pelo grupo
- RF: requisito funcional (o que o sistema deve fazer)
- RNF: requisito não funcional (desempenho, segurança, limites, prazos)
- RESTRICAO: limite imposto (ex.: o que não pode mudar)
- DESCARTADO: alternativa discutida e rejeitada (diga o motivo da rejeição)
- ADIADO: ideia deixada para fase futura
- EM_ABERTO: ponto levantado e não decidido

FORMATO DE SAÍDA (Markdown)
1. Uma tabela por categoria com as colunas: ID | Resumo (1 linha) | Origem
   - ID no formato CAT-NN (ex.: DEC-01, RF-03)
   - Origem no formato [hh:mm] Nome (mais de uma fala, se for o caso)
2. Uma seção "Falas corrigidas ou contraditórias": casos em que um participante
   disse algo e outro corrigiu ou mudou depois. Mostre a fala original, a correção
   e qual versão vale.
3. Uma seção "Ambiguidades": números ou termos que podem ser lidos de mais de uma
   forma. Explique as leituras possíveis, sem escolher uma.
4. Uma seção "Menções ao código existente": arquivos, classes, funções, tabelas ou
   padrões citados na reunião, com a origem.
5. Uma seção "Autoverificação" (ver abaixo).

REGRAS
- Não invente nada. Item sem [hh:mm] Nome não entra.
- Não transforme sugestão isolada em decisão: só é DECISAO se o grupo fechou.
- Se uma informação for tanto decisão quanto requisito, classifique pela função
  principal e cite a outra categoria no resumo.
- Não use travessão "—".
- Salve o resultado em notas/inventario.md.

AUTOVERIFICAÇÃO (faça antes de salvar e registre o resultado na seção 5)
- Releia a transcrição do início ao fim e confirme que nenhuma fala relevante ficou
  de fora. Liste as que você incluiu nesta segunda leitura.
- Confira se cada [hh:mm] Nome existe de fato na transcrição e se o falante está certo.
- Confira se nenhum item DESCARTADO ou ADIADO aparece também como DECISAO ou RF.
- Confira se cada DECISAO foi realmente fechada pelo grupo (cite a fala que fecha).
- Informe a quantidade de itens por categoria e liste os itens sobre os quais você
  ainda tem dúvida de classificação, com o motivo.
```

**Legenda das siglas usadas no inventário** (`notas/inventario.md`). O prompt acima pede IDs no formato CAT-NN; o agente adotou estes prefixos, e a revisão acrescentou as duas últimas categorias:

| Categoria no prompt | Prefixo do ID | Exemplo |
|---|---|---|
| DECISAO | DEC | DEC-01 |
| RF (requisito funcional) | RF | RF-01 |
| RNF (requisito não funcional) | RNF | RNF-01 |
| RESTRICAO | RES | RES-01 |
| DESCARTADO | DESC | DESC-01 |
| ADIADO | ADI | ADI-01 |
| EM_ABERTO | ABE | ABE-01 |
| Dependência organizacional (incluída na Iteração 2) | DEP | DEP-01 |
| Contexto do processo (incluído na Iteração 2) | CTX | CTX-01 |

### Prompt de correção da Fase 4: FDD

Objetivo: aplicar as 3 correções da minha revisão do FDD, principalmente a hipótese H9, que a IA decidiu sozinha.
Adaptação: o FDD partiu do "Prompt para geração de um FDD" do professor; a correção mantém as regras dele ("Mesmas regras de antes") e a autoverificação no fim, agora focada nos trechos alterados.

```text
Revisei o FDD. Aplique as correções abaixo, mantendo todo o resto como está.

1. H9 (payload acima de 64KB): mude a leitura adotada. A mudança de status NÃO é
   desfeita. Na inserção, se o payload serializado passar de 65.536 bytes, o evento
   é gravado direto na DLQ com motivo WEBHOOK_PAYLOAD_TOO_LARGE, sem envio, e um log
   de erro é emitido. Justificativa: a notificação não pode travar a mudança de status
   ([09:04] Bruno) e o evento continua existindo na DLQ ([09:24] Larissa: "erro caso
   ultrapasse"). Atualize em todo o documento: H9, fluxo 4.1 e diagrama, matriz de
   erros (WEBHOOK_PAYLOAD_TOO_LARGE vira código interno, sem status HTTP), invariantes,
   critérios de aceite e riscos.
2. Toda menção a arquivo que ainda não existe deve ter "(novo)" na mesma linha
   (ex.: src/worker.ts na H30).
3. Renomeie "1.1 Premissas" para "1.1 Premissas sobre o código existente" e
   "1.2 Premissas e hipóteses" para "1.2 Lacunas do RFC e hipóteses adotadas".

Mesmas regras de antes.

AUTOVERIFICAÇÃO: confirme as 3 correções, liste todos os trechos alterados por causa
do item 1 e confira de novo que todo caminho citado existe ou está marcado como (novo).
```

### Demais prompts

- [notas/prompts/fase1-correcao.md](notas/prompts/fase1-correcao.md): 6 correções do inventário.
- [notas/prompts/fase2-adrs.md](notas/prompts/fase2-adrs.md): geração dos ADRs no formato MADR.
- [notas/prompts/fase2-correcao.md](notas/prompts/fase2-correcao.md): 2 correções nos ADRs 002 e 006.
- [notas/prompts/fase3-rfc.md](notas/prompts/fase3-rfc.md): geração do RFC.
- [notas/prompts/fase3-correcao.md](notas/prompts/fase3-correcao.md): tamanho e lacuna da criação do pedido.
- [notas/prompts/fase4-fdd.md](notas/prompts/fase4-fdd.md): geração do FDD.
- [notas/prompts/fase5-prd.md](notas/prompts/fase5-prd.md): geração do PRD.
- [notas/prompts/fase5-correcao.md](notas/prompts/fase5-correcao.md): referência do R2 e concisão.
- [notas/prompts/fase6-tracker.md](notas/prompts/fase6-tracker.md): geração do Tracker.
- [notas/prompts/fase7-readme.md](notas/prompts/fase7-readme.md): geração deste README.

## Iterações e ajustes

### Onde a IA errou ou foi superficial

1. **Inventário com classificação errada (Fase 1).** A v1 tinha 70 itens e pegou pontos difíceis, como a correção do `customer_id` ([09:31] Marcos × [09:32] Larissa), mas classificou `publishWebhookEvent` como em aberto, quando foi aprovado em [09:41] Diego; esqueceu dois descartes (injetar o repository inteiro no `OrderService` e enviar items no payload); tratou "documentar no portal" como requisito; ignorou a fala [09:50] da Larissa sobre abrir o doc para revisão; e listou como contradição a "uma hora de reunião", que é ruído. Mudança: prompt com 6 correções; a versão 2 ficou com 71 itens e 312 citações validadas por script. Limite percebido: só com a transcrição, a IA não detecta conflitos com o código.

2. **Divergência falsa e divergência ausente nos ADRs (Fase 2).** Conferindo o código, o agente achou divergências reais (ex.: `NotFoundError` com código fixo `NOT_FOUND`, User sem vínculo com Customer). Porém, no ADR-002 leu "Trigger no banco a gente até tem" ([09:09] Diego) como triggers do projeto, quando a fala se refere ao recurso do MySQL. E no ADR-006 deixou passar o mesmo caso do `NotFoundError` no `ValidationError`: a recusa de URL http no Zod ([09:23] Sofia) sairia como `VALIDATION_ERROR`, e não `WEBHOOK_INVALID_URL` ([09:28] Bruno). Mudança: prompt com 2 correções; só o ADR-002 e o ADR-006 mudaram.

3. **RFC longo e sem uma lacuna do código (Fase 3).** A v1 tinha 1.886 palavras, acima do pedido, e a tabela de 9 alternativas repetia os ADRs. Faltou uma lacuna que só o código mostra: o status `PENDING` é gravado na criação do pedido (`src/modules/orders/order.service.ts`, `create`), fora do `changeStatus`, e não se discutiu se a criação gera notificação. Mudança: 5 alternativas de arquitetura na tabela, as demais remetidas aos ADRs 002, 003 e 007, a lacuna incluída e cerca de 1.800 palavras. O agente também enxugou frases fora do pedido; conferi no diff, sem perda relevante.

4. **A IA tomou uma decisão de negócio no FDD (Fase 4).** Na H9, o agente decidiu que payload acima de 64KB desfaz a mudança de status do pedido. A reunião só diz "erro caso ultrapasse" ([09:24] Larissa). Também citou `src/worker.ts`, arquivo ainda inexistente, sem a marca "(novo)", e repetiu títulos na seção 1. Mudança: prompt com 3 correções (o segundo bloco acima). A H9 foi trocada e propagada pelos fluxos 4.1 e 4.2, diagrama, matriz, invariantes, logs, critério C5 e risco novo RK12. O agente acrescentou a checagem de tamanho no worker, para um replay da DLQ não enviar corpo acima de 64KB; aceitei.

5. **PRD com referência errada e inchado (Fase 5).** O risco R2 citava a hipótese H25 (métricas) para "registro de autoria", que está no FDD seção 8 (log `webhook_config_changed`). E o PRD tinha 5.299 palavras, contra 1.130 e 1.859 dos exemplos do professor, repetindo detalhe técnico do FDD (75 menções a hipóteses) e alternativas técnicas do RFC. Mudança: cerca de 2.600 palavras, R2 corrigido (nenhuma outra referência errada entre as 39 conferidas), as referências H1 a H34 trocadas por uma nota única que remete ao FDD, seção 1.2, e "Fora de escopo" só com escopo de produto.

### Decisões conscientes

- **RFC mantido "Em revisão".** A transcrição só registra a intenção de revisão ([09:50] Larissa: abrir o doc de design e marcar sessão com Bruno e Diego), não a aprovação. Marcar como aprovado seria inventar um fato. Os ADRs estão "Aceito" porque as decisões foram fechadas na reunião (resumo confirmado em [09:49]); o RFC ainda tem 3 questões em aberto e 7 lacunas. Faltam a sessão de revisão, a resposta às questões em aberto (principalmente a Q2, identificação do cliente) e a decisão das lacunas que bloqueiam a implementação. Ajuste manual: incluí nos metadados "Redação: Cleber Xavier, a partir da reunião conduzida por Larissa (Tech Lead)".
- **H9 do FDD, opção B.** A mudança de status não é desfeita; o evento vai direto para a DLQ com motivo `WEBHOOK_PAYLOAD_TOO_LARGE`. É mais coerente, porque a notificação não pode travar a operação do pedido ([09:04] Bruno), e o ADMIN pode atuar depois pela DLQ.
- **PRD enxugado.** Documentos extensos e repetitivos prejudicam o pacote. Defini a meta de cerca de 2.500 palavras: cada documento na sua altura, sem repetir os outros.
- **FDD mantido.** Com cerca de 9.600 palavras e 34 hipóteses, ficou sem iteração de concisão: o enunciado define o FDD como o documento profundo do pacote e ele atende a todos os critérios. Mexer nele exigiria refazer o Tracker.
- **Tracker aceito sem correção.** 205 itens identificáveis, 198 linhas; cobertura 96,6%, TRANSCRICAO 83,3% e 33 linhas CODIGO (metas: 80%, 70% e 5). Meu script recalculou as metas e uma amostragem de 10 linhas confirmou que as falas sustentam os itens. Os 7 itens sem origem direta (ex.: meta de adoção 3 de 3, "só 2xx é sucesso", falta de listagem da DLQ) ficaram fora da tabela, com o motivo: é o tracker cumprindo o papel de detector de alucinação.
- **Data da reunião não deduzida.** A transcrição só diz "quinta-feira"; nenhuma data foi deduzida.
- **Alternativas do ADR-006 mantidas.** Id auto incremental e mesmo PrismaClient são escolhas internas ao reuso, mas são alternativas reais discutidas na reunião.

### Iterações principais por documento

| Documento | Iterações | Resultado |
|---|---|---|
| Inventário (`notas/inventario.md`) | 2 | 70 itens na v1; 71 itens na v2 com as 6 correções |
| ADRs | 2 | 8 ADRs; v2 corrigiu ADR-002 e ADR-006 |
| RFC | 2 + ajuste manual | 1.886 palavras na v1; cerca de 1.800 na v2 |
| FDD | 2 | H9 trocada para a opção B; marca "(novo)" e títulos |
| PRD | 2 | 5.299 palavras na v1; cerca de 2.600 na v2 |
| Tracker | 1 | aceito sem correção |

## Como navegar a entrega

Ordem sugerida de leitura:

1. [docs/PRD.md](docs/PRD.md): por que e o quê; problema, público, escopo, 12 RFs, metas e riscos.
2. [docs/RFC.md](docs/RFC.md): a proposta técnica em revisão, com alternativas descartadas e questões em aberto.
3. [docs/adrs/README.md](docs/adrs/README.md): índice dos 8 ADRs, cada um com uma decisão fechada e seu porquê.
   [ADR-001](docs/adrs/ADR-001-padrao-outbox-no-mysql-na-transacao-de-status.md) Outbox; [ADR-002](docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md) worker com polling; [ADR-003](docs/adrs/ADR-003-retry-com-backoff-e-dlq-em-tabela-separada.md) retry e DLQ; [ADR-004](docs/adrs/ADR-004-autenticacao-hmac-sha256-com-secret-por-endpoint.md) HMAC; [ADR-005](docs/adrs/ADR-005-garantia-at-least-once-com-x-event-id.md) at-least-once; [ADR-006](docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md) reuso de padrões; [ADR-007](docs/adrs/ADR-007-snapshot-do-payload-na-insercao-da-outbox.md) snapshot do payload; [ADR-008](docs/adrs/ADR-008-integracao-orders-webhooks-por-funcao-na-transacao.md) integração por função na transação.
4. [docs/FDD.md](docs/FDD.md): como construir; fluxos, contratos, matriz de erros `WEBHOOK_*`, integração com o código e hipóteses.
5. [docs/TRACKER.md](docs/TRACKER.md): a origem de cada item na transcrição ou no código.

Material de apoio ao processo:

- [notas/diario.md](notas/diario.md): registro de cada fase, iteração e decisão.
- [notas/inventario.md](notas/inventario.md) e [notas/inventario-v1.md](notas/inventario-v1.md): inventário final e primeira versão.
- [notas/prompts/](notas/prompts/): todos os prompts usados.
- [TRANSCRICAO.md](TRANSCRICAO.md): a reunião original.
