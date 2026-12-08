Revisei o RFC. Aplique as correções abaixo, mantendo todo o resto como está.

1. Tamanho: o RFC está com cerca de 1.900 palavras, acima do limite. Na seção 4,
   mantenha só as alternativas de arquitetura (disparo síncrono, Redis, trigger do
   banco, exactly-once e secret global). Remova as demais da tabela e acrescente
   abaixo dela uma linha dizendo que alternativas de parâmetro e modelagem (worker
   na API, retry indefinido ou 3 tentativas, DLQ como status, montar o conteúdo no
   envio) estão registradas nos ADRs 002, 003 e 007.
2. Inclua em "Lacunas identificadas na revisão" este ponto, identificado no código:
   a reunião trata apenas a mudança de status ([09:40] Bruno), mas o status inicial
   PENDING é gravado na criação do pedido, fora desse fluxo
   (src/modules/orders/order.service.ts, método create). Não foi discutido se a
   criação do pedido gera notificação.

Mesmas regras de antes. Não leia o código: a informação do item 2 já está dada aqui.

AUTOVERIFICAÇÃO: confirme as 2 correções, informe a nova contagem de palavras e
confira se as falas citadas e os links continuam válidos.
