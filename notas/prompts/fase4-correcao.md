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
