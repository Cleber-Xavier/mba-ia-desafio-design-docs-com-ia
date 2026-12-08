# ADR-004: Autenticação HMAC-SHA256 com secret por endpoint e rotação
**Status:** Aceito
**Data:** 2026-12-07
**Origem da decisão:** reunião técnica de quinta-feira (data não registrada na transcrição)
**ADRs relacionados:** ADR-005, ADR-006, ADR-007

## Contexto e Problema
Os webhooks expõem dados de pedidos para endpoints fora da infraestrutura da plataforma. O cliente precisa conseguir validar que a requisição veio de fato da plataforma e que ninguém adulterou o conteúdo no caminho ([09:19] Sofia). O escopo é apenas outbound: a plataforma envia, os clientes recebem (RES-01). Já houve cliente que vazou secret em log da própria aplicação ([09:22] Diego).

## Fatores de Decisão
- Autenticidade e integridade da mensagem verificáveis pelo cliente.
- Limitar o impacto de vazamento de uma secret.
- Permitir troca de secret sem interromper a integração do cliente.
- Usar padrão de mercado com bibliotecas disponíveis para qualquer cliente.

## Alternativas Consideradas
1. HMAC-SHA256 com secret única por endpoint de webhook, gerada pela plataforma, com rotação e grace period de 24h (escolhida).
2. HMAC com uma secret global da plataforma.

## Decisão
Cada requisição de webhook é assinada com HMAC-SHA256 sobre o corpo do request, e a assinatura vai no header `X-Signature` ([09:20] Sofia; [09:22] Sofia). Cada endpoint de webhook cadastrado tem sua própria secret, gerada pela plataforma e devolvida ao cliente na criação ([09:31] Marcos), armazenada junto com url, `customer_id` e estado ativo na configuração do webhook ([09:21] Bruno; [09:21] Sofia).

A secret é rotacionável pela API: ao rotacionar, a secret antiga continua válida por 24 horas em paralelo com a nova e depois deixa de valer ([09:21] Sofia).

## Prós e Contras das Alternativas
**Secret por endpoint com rotação (escolhida)**
- Pró: vazamento de uma secret afeta só um endpoint; o cliente troca a secret sem janela de indisponibilidade; HMAC-SHA256 é padrão de mercado ([09:20] Sofia).
- Contra: uma secret por endpoint para gerar, guardar e proteger; a rotação traz o estado de duas secrets válidas ao mesmo tempo.

**Secret global da plataforma**
- Pró: uma única secret para gerenciar.
- Contra: se vaza uma, vaza tudo ([09:21] Sofia). Descartada.

## Consequências
### Positivas
- O cliente verifica origem e integridade de cada requisição com bibliotecas comuns.
- O raio de impacto de um vazamento fica restrito a um endpoint de um cliente.
- Rotação com grace period permite reagir a vazamentos sem quebrar a integração.

### Negativas
- Trade-off: ganha-se isolamento entre clientes e capacidade de rotação, paga-se com gestão de secrets por endpoint (armazenamento sensível no banco e janela com duas secrets válidas).
- A plataforma passa a guardar secrets de clientes no MySQL, o que exige cuidado no acesso e em logs. A lista de redact do logger atual (`createLogger` em `src/shared/logger/index.ts`) cobre password, passwordHash, token, accessToken e headers de autorização, mas não um campo de secret de webhook.
- A entrega depende da revisão de segurança da Sofia sobre HMAC e geração de secret, com pelo menos dois dias úteis antes do deploy ([09:46] Sofia).
- Ponto em aberto: a decisão fala em HMAC "sobre o corpo do request" ([09:22] Sofia) e o resumo em "sobre payload" ([09:48] Larissa). Não ficou definido se são o mesmo conteúdo serializado, nem se o `X-Timestamp` entra na assinatura.
- Ponto em aberto: o início da janela de 24h (pedido de rotação ou primeiro uso da nova secret) e se, durante a janela, o envio é assinado com as duas secrets ou só com a nova.

## Referências
- [09:19] Sofia; [09:20] Sofia; [09:21] Sofia; [09:21] Bruno; [09:22] Diego; [09:22] Sofia; [09:31] Marcos; [09:46] Sofia; [09:48] Larissa
- `src/shared/logger/index.ts`
- `prisma/schema.prisma`
