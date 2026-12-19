# Adaptarlo a tu pipeline

Este repo no incluye el pipeline de la demo (`evtpipe-dev`): vive en otro repositorio. El agente es independiente
del pipeline, pero hay lugares donde el nombre y la forma de la demo están escritos. Para apuntarlo al tuyo:

| Qué cambiar | Dónde |
|---|---|
| Nombre del proyecto y entorno del pipeline | `pipeline_project` y `pipeline_env` en `infra/variables.tf` |
| Repo donde se abren los PR | `github_repo` en `infra/variables.tf` (por defecto, el repo de la demo) |
| Nombres de buckets y log group por defecto | `META_BUCKET`, `QUARANTINE_BUCKET`, `PIPELINE_LOG_GROUP` en `agent/main.py` (también salen de `infra/versions.tf`) |
| Nombre `evtpipe-dev` en las instrucciones del agente | `agent/runbook.md` |
| Asunto del correo | `subject` en `publish()`, `agent/main.py` |
| Prefijo para los scripts de la demo | `PIPELINE_PREFIX` en `demo/_env.sh` |
| Checkout del pipeline para `make happy` | variable `PIPELINE_DIR` |

## Lo que tu pipeline debe ofrecer para que el diagnóstico funcione

El agente fue escrito contra estos puntos. Sin ellos, su diagnóstico será distinto:

- Una máquina de estados de Step Functions cuyo fallo deja el motivo en el historial (`TaskFailed` con `cause`).
- Logs estructurados en JSON con un `run_id` por ejecución, en un log group conocido.
- Un `manifest.json` por corrida con métricas de rechazo (`rejections_by_reason`, `unexpected_fields`).
- Un contrato de datos versionado en el repo (`contracts/`) y tests que lo cubran.

Si tu pipeline es distinto, empieza ajustando `agent/runbook.md`: es donde se le dice al agente dónde mirar.
