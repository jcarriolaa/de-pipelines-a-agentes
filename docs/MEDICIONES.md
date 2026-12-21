# Mediciones

Seis corridas reales del 9 y 10 de octubre de 2026 (AgentCore + Sonnet 4.6 en Bedrock, us-east-1).
El costo sale del campo `total_cost_usd` que devuelve el SDK. No incluye infraestructura.

| # | Hora | Falla → correo | Agente | Turnos | Costo | Resultado |
|---|------|----------------|--------|--------|-------|-----------|
| 1 | 13:22 | — | — | — | — | No completó: 403 de Bedrock (permisos de Marketplace en el rol y método de pago inválido) |
| 2 | 14:06 | 70 s | 58 s | 7 | $0.19 | Diagnóstico correcto, solo correo |
| 3 | 16:35 | 88 s | 79 s | 14 | $0.28 | Draft PR #1, CI en verde |
| 4 | 18:35 | ~2 min | 103 s | 16 | $0.39 | Draft PR #2 |
| 5 | 00:06 | 72 s | 70 s | 14 | $0.26 | Draft PR #3, el agente corrió `pytest` (5/5) |
| En vivo | 12:28 | 55 s | 53.5 s | 14 | $0.26 | Draft PR #4, 0 denegaciones |

- Tiempo típico de la falla al correo: ~1.5 minutos (de 55 s a ~2 min).
- Costo por incidente: $0.19 solo diagnóstico; $0.26–0.39 con draft PR.
- No se midió el costo de infraestructura por día.

## Lo que salió mal

- **Corrida 1:** Bedrock devolvió 403. Faltaban `aws-marketplace:ViewSubscriptions` y `aws-marketplace:Subscribe`
  en el rol del agente y un método de pago válido en la cuenta. La suscripción se activó en 93 s.
- **Corrida 1:** el dispatcher lanzó 5 agentes por una falla (boto3 corta a los 60 s y reintenta). Se corrigió con
  `read_timeout = 880` y un solo intento.
- **Prueba local:** una regla de permisos de S3 mal escrita le negaba el manifest: 27 turnos y $0.69. Corregida:
  7 turnos y $0.19.
