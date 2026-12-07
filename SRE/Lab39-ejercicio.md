Evalúa el proyecto del curso contra cada factor. Completa la tabla:


| Factor               | Descripción                        | ¿Implementado? | Evidencia en el proyecto            |
| -------------------- | ----------------------------------- | --------------- | ----------------------------------- |
| I. Codebase          | Un repo, múltiples deploys         | ✅              | `devops-proyecto` en GitHub         |
| II. Dependencies     | Dependencias declaradas             | ✅              | `requirements.txt`                  |
| III. Config          | Config en variables de entorno      | ✅              | ConfigMap + Secrets en K8s          |
| IV. Backing services | DB como servicio adjunto            | ✅              | PostgreSQL en Docker Compose        |
| V. Build/Release/Run | Etapas separadas                    | ✅              | CI (build) → CD staging → CD prod |
| VI. Processes        | App stateless                       | ✅              | Los pods no guardan estado local    |
| VII. Port Binding    | Expone servicio por puerto          | ✅              | `EXPOSE 8000` en Dockerfile         |
| VIII. Concurrency    | Escalar via procesos                | ✅              | `replicas: 2` en Deployment         |
| IX. Disposability    | Arranque rápido, shutdown graceful | ⚠️            | Sin graceful shutdown explícito    |
| X. Dev/Prod Parity   | Dev = Prod                          | ✅              | Misma imagen en todos los ambientes |
| XI. Logs             | Logs como streams                   | ✅              | stdout → kubectl logs              |
| XII. Admin processes | Admin tasks como one-off            | ⚠️            | No implementado explícitamente     |

### Acciones de mejora para factores en ⚠️:

#### Factor IX: Disposability – Graceful Shutdown

**¿Qué es?**
Cuando Kubernetes detiene tu app (durante deploys, updates, etc.), envía una señal especial. Tu app tiene ~30 segundos para terminar limpiamente. Sin esto, puedes perder datos.

**¿Qué problema ves ahora?**
En `devops-proyecto/app.py` no hay código para escuchar esa señal. Si Kubernetes detiene el pod, simplemente se muere sin avisar.

#### Factor XII: Admin Processes – Tareas Administrativas

**¿Qué es?**
Tareas como "generar reportes", "limpiar datos antiguos", "hacer backups" deben ejecutarse como **procesos separados**, no dentro de la app principal.
