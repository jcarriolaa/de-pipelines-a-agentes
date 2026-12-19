# Arquitectura

Un evento de Step Functions en `FAILED` despierta a un agente que diagnostica en solo lectura y propone
el arreglo como *draft PR*. Este documento explica cada pieza y por qué está ahí.

![Arquitectura](img/arquitectura.png)

## Flujo

1. **Falla.** Una ejecución de Step Functions termina en `FAILED` o `TIMED_OUT`.
2. **EventBridge.** La regla (`infra/eventbridge.tf`) filtra el evento nativo `Step Functions Execution Status Change`
   de esa máquina de estados. Llega en segundos; una alarma de CloudWatch tardaría más.
3. **Dispatcher.** Una Lambda (`infra/dispatcher/handler.py`) llama a `InvokeAgentRuntime` de forma síncrona,
   con un solo intento.
4. **AgentCore Runtime.** Corre el contenedor del agente (`agent/`), en una microVM por sesión.
5. **Loop del agente.** El Agent SDK ejecuta percibir → razonar → actuar → verificar, guiado por
   `agent/runbook.md`, con una lista cerrada de herramientas.
6. **Runtime determinístico.** `agent/main.py` valida el diff, hace commit, abre el draft PR y publica el
   diagnóstico en SNS. El modelo no hace nada de esto.

## Quién hace qué

| Lo decide el modelo | Lo hace código determinístico (`agent/main.py`) |
|---|---|
| Qué comandos de lectura ejecutar, en qué orden | Clonar el repo y preparar la rama `agent/*` |
| La causa y la evidencia | Verificar que el diff solo toque `contracts/`, `src/` y `tests/` |
| El arreglo propuesto y sus tests | Commit, push y apertura del draft PR |
| Si necesita ayuda humana (`requiere_humano`) | Correo por SNS, limpieza de IDs de cuenta, topes de turnos y presupuesto |

## Un evento, un diagnóstico

Hay tres lugares donde algo puede reintentar. Los tres están controlados para que una falla dispare un solo agente:

| Capa | Configuración | Archivo |
|---|---|---|
| EventBridge → Lambda | `maximum_retry_attempts = 2`, `maximum_event_age = 600` | `infra/eventbridge.tf` |
| Lambda asíncrona | `maximum_retry_attempts = 0` | `infra/dispatcher.tf` |
| boto3 dentro del dispatcher | `total_max_attempts = 1`, `read_timeout = 880` | `infra/dispatcher/handler.py` |

## Los candados

![Loop y candados](img/loop-y-candados.png)

| Candado | Dónde | ¿Depende del modelo? |
|---|---|---|
| Lista cerrada de comandos + `permission_mode="dontAsk"` | `agent/main.py` | Lo aplica el SDK; su punto débil es el match de prefijo |
| Sin subagentes ni herramientas web | `agent/main.py` | Igual |
| `max_turns` (40) y `max_budget_usd` ($1) | `agent/main.py`, `infra/variables.tf` | No |
| Rol IAM de solo lectura + `Deny` explícito | `infra/iam.tf` | No |
| El diff solo puede tocar `contracts/`, `src/` y `tests/` | `open_pull_request()` | No |
| Draft PR, nunca merge | GitHub | No |
| El token de GitHub no está en el entorno ni en `.git/config` del agente | `agent/main.py` | Parcial: ver límites |

### Límites conocidos

- El rol del agente puede leer el secreto del token de GitHub (`secretsmanager:GetSecretValue`). El modelo no lo
  tiene a la vista, pero no es imposible que lo alcance. Mitigación: token *fine-grained*, un solo repo,
  permisos de Contents y Pull requests, y revocarlo al terminar.
- `aws-marketplace:Subscribe` (sid `BedrockModelSubscription`) solo se necesita para habilitar el modelo.
  Quítalo del rol después.
- La lista cerrada es un match de prefijo sobre el comando. Por eso el runbook pide un comando `aws` por llamada,
  sin pipes ni `&&`.

## Por qué estas decisiones

- **Evento nativo en vez de alarma:** llega en segundos y trae el ARN de la ejecución.
- **Invocación síncrona con un solo intento:** cada reintento arrancaba otro agente sobre la misma falla.
- **Salida estructurada (JSON Schema):** el runtime construye el correo y el PR sin parsear texto libre.
- **Un solo contenedor para AgentCore y Fargate:** `AGENT_MODE=agentcore` levanta el contrato HTTP; sin ella corre una vez.
  Fargate es el plan B (`make runtime-fargate`).
- **Draft PR en vez de merge:** el agente resuelve el síntoma; si el cambio es el correcto, lo decide una persona.
- **Modelo con ID completo, no alias:** las mediciones de costo dependen del modelo exacto.

## Observabilidad

El agente escribe una línea JSON por evento (`agent_start`, `repo_ready`, `tool_use`, `tool_result`, `agent_text`,
`pr_opened`, `published`, `agent_result`) en CloudWatch Logs. `agent_result` incluye turnos, duración,
`total_cost_usd` y denegaciones de permisos. Para verlo en vivo: `make watch`.
