Revisei o notas/inventario.md contra a transcrição. Aplique as correções abaixo,
mantendo todo o resto como está.

CORREÇÕES
1. ABE-02 (publishWebhookEvent): reclassifique como DECISAO. Bruno propôs em [09:41]
   e Diego aprovou em [09:41] ("função pura recebendo o tx. Não precisa injetar
   repository inteiro"); Larissa segue a reunião sem objeção em [09:42].
2. Inclua em DESCARTADO a alternativa "injetar o repository inteiro do webhook no
   OrderService", com o motivo dado em [09:41] Diego.
3. RF-14 (documentar no portal do desenvolvedor) não é função do sistema, é ação do
   PM. Tire de RF e crie uma seção nova "Dependências organizacionais" com esse item.
4. Inclua em DESCARTADO "enviar os items do pedido no payload", com o motivo dado em
   [09:43] Diego.
5. A fala [09:50] Larissa (abrir o doc de design e marcar revisão com Bruno e Diego)
   não é só administrativa: registre-a numa seção nova "Contexto do processo", pois
   define o status e os revisores do documento técnico.
6. Remova a contradição 8 ("uma hora de reunião"): não afeta nenhum requisito.

REGRAS
- Renumere os IDs afetados sem deixar buracos e atualize todas as referências
  cruzadas (ex.: "ver DEC-09").
- Mesmas regras de antes: nada sem [hh:mm] Nome, sem travessão "—".

AUTOVERIFICAÇÃO
- Confirme, item a item, que as 6 correções foram aplicadas.
- Confira se alguma referência cruzada ficou apontando para um ID que mudou.
- Atualize a contagem por categoria na seção de autoverificação.
- Acrescente no topo do arquivo a linha "Versão 2: correções da revisão humana aplicadas".
