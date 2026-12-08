Revisei os ADRs contra a transcrição e o código. Aplique as correções abaixo,
mantendo todo o resto como está.

1. ADR-002: remova a "divergência" sobre triggers. Em [09:09] Diego, "Trigger no
   banco a gente até tem" se refere ao recurso do MySQL (o banco suporta triggers,
   mas elas não notificam processo externo), não a triggers existentes no projeto.
2. ADR-006: inclua em Consequências Negativas a divergência de validação. A recusa
   de URL http foi decidida como validação no schema Zod ([09:23] Sofia), mas
   src/middlewares/validate.middleware.ts converte todo ZodError em ValidationError,
   cujo código é fixo VALIDATION_ERROR (src/shared/errors/http-errors.ts). Assim, a
   recusa não sai como WEBHOOK_INVALID_URL ([09:28] Bruno). Ajuste a frase das
   Consequências Positivas que cita o validate como padrão confirmado.

Mesmas regras de antes (formato MADR, nada sem origem, sem travessão, no máximo
5 arquivos em Referências).

AUTOVERIFICAÇÃO: confirme as 2 correções, confira se as Referências do ADR-006
continuam com no máximo 5 arquivos e se todos os caminhos existem.
