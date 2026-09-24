# Ambientes Neon — T3 / T15

Verificado **2026-09-24**. No se incluyen IDs de proyecto, rama o endpoint. Inventario complementario: [snapshot inmutable de Infra](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Infra/blob/3f66603fbff2ce3c15f8a58bb966cb289403dbd0/neon-db/docs/neon-inventario.md).

## Mapeo acordado y estado

| Ambiente | Rama Git | Entorno GitHub | Rama Neon | Estado |
| --- | --- | --- | --- | --- |
| Dev | `dev` | `dev` | `dev` | Ramas presentes; Git exige PR y dos aprobaciones; entorno sin protecciones |
| Preprod | `preprod` | `preprod` | `staging` | Ramas presentes; Git exige PR pero cero aprobaciones mínimas; entorno sin protecciones |
| Producción | `main` | `production` | `production` | Rama Neon presente; Git `main` no apareció en la consulta API del 2026-09-24; entorno requiere revisor y restringe a `main` |

El entorno heredado `staging` sigue presente y permite la rama Git `staging`; no coincide con el objetivo. El inventario de Backend con fecha 2026-09-10 registró Git `main` y `test`; la consulta del 2026-09-24 ya no los encontró. El registro separado de GitHub Environments del 2026-09-10 solo mostraba `dev` y `copilot`, mientras `preprod`, `production` y el heredado `staging` aparecieron en la revisión del 2026-09-24. Cuándo y por qué cambió el inventario de ramas no está verificado; investigarlo antes del corte ([Infra #15](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Infra/issues/15)). No se modificaron políticas. `preprod` no exige aprobaciones mínimas, frente a dos en `dev`; es una brecha de promoción que debe resolverse. La rama `prod` se conserva sin cambiar su propósito y aún contiene el flujo heredado `deploy-prod`; su activación mediante una variable de organización no pudo verificarse. Revisar/deshabilitar esa ruta como parte del corte.

## Migraciones y despliegues

El control propuesto en Backend PR [#30](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/pull/30) comprobaría un evento `push` exitoso cuyo commit corresponda exactamente a la fusión de una PR en su rama destino, revalidaría el SHA vigente y serializaría las migraciones. El PR está como borrador; aún no es un flujo de trabajo activo en la rama protegida. En la propuesta, la tarea no recibe credenciales para PR sin fusionar.

No hay una ruta de despliegue verificada actualmente: los nuevos flujos no se han activado. La configuración GitHub revisada no muestra secretos Neon en el repositorio ni en sus entornos; los secretos de organización no se pudieron verificar. Cloud Run y Secret Manager requieren GCP, que aún no está disponible para validación. Los disparadores de Terraform Cloud Build permanecen deshabilitados por defecto. Inspeccionar el plan real antes de aplicarlo: `github_trigger_enabled=false` puede planificar la destrucción de un disparador GCP existente; no aplicar si el plan incluye destroy/replace sin aprobación explícita. Cambiar la rama objetivo de `prod` a `main` también puede actualizar o recrear el disparador, con riesgo de interrupción o de dejar una ruta inesperada; exigir revisión del plan y aprobación antes del cambio.

El bootstrap Django del 2026-09-11 aplicó 28 migraciones en `dev` y `staging`. La evidencia de renombres del 2026-09-12 registró 31 entradas; el ledger consultado el 2026-09-24 registra 38 en cada una: cinco migraciones posteriores de `accounts`, más `feed.0001_initial` y `notifications.0001_initial`. El ledger confirma su presencia, pero no identifica quién o qué workflow las ejecutó; investigar esa escritura fuera de la ruta propuesta antes de aceptar T9 o dar por listo el release gate (Infra [#9](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Infra/issues/9)). La API comparó definiciones de tablas usando production como base, pero no se consultó su ledger; las notas históricas solo acreditan que en el bootstrap no se aplicaron aquellas migraciones de dominio ni semillas allí. Quedan diferencias no tabulares entre `dev`/`staging` por clasificar en T9. Usar PostgreSQL efímero para CI; no crear ramas Neon por PR. Los datos demo van solo en local/dev, nunca en preprod/production. Ver [Inventario](Neon-inventario).

## Guardas previas a production

1. Resolver la discrepancia de la rama `main` en [Infra #15](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Infra/issues/15), incluido qué workflows contenía la referencia histórica y cuál es el estado/plan actual.
2. Desactivar o controlar la ruta heredada `prod`, los workflows de despliegue antiguos y cualquier disparador GCP existente; verificarlo antes de recrear o usar `main`. GCP sigue sin estar configurado para inspeccionar el estado real de triggers.
3. Crear/proteger `main` desde un commit revisado que no contenga workflows de producción legacy activos. No hacer push a `main` hasta validar protección, gates y corte con el equipo.
4. Configurar credenciales seguras con roles separados app/migrator y aprobación de release.
5. Probar la misma imagen y migración en preprod; validar la desviación de esquema de production, recuperación/PITR y reversión o arreglo hacia adelante.
6. Obtener autorización explícita antes de cualquier migración production.

El desarrollo local sin credenciales Neon está documentado en el [recorrido de Backend](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/blob/dev/docs/database-walkthrough.md). Configuración GCP, Secret Manager y pruebas de servicios desplegados siguen pendientes; el esquema núcleo ya aplicado en `dev`/`staging` no significa que PR33, las políticas de servicio o la aceptación de production estén completados.

GCP no bloquea las pruebas PostgreSQL en CI, el diseño del control de migraciones ni la preparación local; sí bloquea Cloud Run, Secret Manager y las mediciones del entorno de ejecución.

## Política operativa de ramas y reset

- Solo el operador de Infra crea o elimina ramas Neon; suplente pendiente. No se automatizan ramas por PR en este proyecto Free.
- Solo `dev` puede resetearse desde `staging`, dentro de una ventana acordada, notificando a los tres equipos y preservando trabajo pendiente. Nunca resetear `staging` ni `production`.
- No se realizó ningún reset durante las verificaciones documentadas aquí.
- Después de un reset, verificar roles, grants y referencias de conexión: las ramas heredan estado/roles; no reutilizar credenciales heredadas de `staging`.
- Versionar migraciones aprobadas en Django, nunca generarlas desde el estado mutable de una rama Neon. Una rama desechable de recuperación requiere propósito, expiración y evidencia antes de retirarla.
