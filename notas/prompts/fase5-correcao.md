Revisei o PRD. Aplique as correções abaixo.

1. Risco R2, mitigação "Registro de autoria em toda alteração de configuração":
   a referência "(Hipótese H25)" está errada; H25 trata de métricas derivadas de
   logs. Troque por "([FDD](FDD.md), seção 8, log webhook_config_changed)".
   Confira no documento inteiro se outra citação de hipótese do FDD aponta para
   conteúdo diferente do que o texto afirma, corrija e liste.

2. Concisão: o PRD está com cerca de 5.300 palavras; a meta é cerca de 2.500.
   O PRD é o documento leve do pacote e não deve repetir RFC nem FDD.
   - Requisitos funcionais: mantenha os 12 e a estrutura (descrição, fluxo,
     exceções, erros, prioridade, origem), mas só com o que importa ao produto.
     Exceções técnicas (ordem com retry, tamanho do payload, formato da assinatura,
     interrupção do worker) saem e ficam no FDD.
   - Hipóteses: tire as referências H1 a H34 espalhadas no texto. Deixe uma nota
     única no topo: "Leituras adotadas onde a reunião não decidiu estão no FDD,
     seção 1.2". Mantenha apenas as hipóteses próprias do PRD (HP1 a HP8), que
     são de produto.
   - Fora de escopo: deixe só escopo de produto (descartado, adiado ou em aberto).
     Alternativas técnicas descartadas (envio síncrono, exactly-once) saem; já
     estão no RFC.
   - Contexto e problema: no máximo 250 palavras.
   - Não perca nenhuma origem [hh:mm] Nome dos requisitos, objetivos e riscos.

Os critérios do enunciado continuam obrigatórios: ≥8 requisitos funcionais,
≥1 meta quantitativa, ≥2 itens fora de escopo descartados ou adiados na reunião,
≥2 riscos com probabilidade, impacto e mitigação. Mesmas regras de antes.

AUTOVERIFICAÇÃO: confirme a correção do R2, informe a nova contagem de palavras
por seção e confirme, item a item, que os critérios do enunciado continuam
atendidos.
