# T1 — Inventario Neon y tooling de Infra

Verificado el **2026-09-24** mediante Neon CLI/API y GitHub API. Esta página omite identificadores; algunos documentos históricos enlazados y el historial de la wiki pueden contener resource IDs, que son metadatos no secretos. No se hizo una reescritura global del historial. Ticket: [Infra #1](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Infra/issues/1). Detalle complementario: [snapshot inmutable de Infra](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Infra/blob/3f66603fbff2ce3c15f8a58bb966cb289403dbd0/neon-db/docs/neon-inventario.md).

## Inventario observado

| Campo | Estado observado |
| --- | --- |
| Proyecto / base | GreenITESO / `neondb` |
| Plan, región, PostgreSQL | Free v3; AWS `us-east-2` (Ohio); PostgreSQL 18 |
| Ramas Neon | `dev`, `staging`, `production`; `production` es la predeterminada |
| Retención PITR | 21,600 s (6 h), además sujeta al límite de volumen del plan |
| Ramas usadas / límite Free | 3 / 10 por proyecto; no crear ramas por PR |
| Responsable y suplente | Fernando Ramos; suplente pendiente de nombramiento |

Los grants de roles least-privilege se verificaron en las tres ramas el **2026-09-11**. Los logins positivos app/migrador se probaron en `dev` y `staging`; las denegaciones entre ambientes siguen pendientes y production no tiene credenciales activas verificadas. La evidencia histórica está en [roles](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Infra/blob/3f66603fbff2ce3c15f8a58bb966cb289403dbd0/neon-db/docs/evidence/neon-roles-2026-09-11.md).

El bootstrap Django del **2026-09-11** aplicó 28 migraciones en `dev` y `staging`; esa evidencia indicó que entonces no se ejecutaron migraciones de dominio ni seeds en `production`. No se consultó el ledger de production en la revalidación actual. Ver [evidencia histórica de esquema](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Infra/blob/3f66603fbff2ce3c15f8a58bb966cb289403dbd0/neon-db/docs/evidence/neon-schema-2026-09-11.md).

En la revalidación del **2026-09-24**, la comparación de schema API usando `production` como base reportó 23 definiciones `CREATE TABLE` del esquema `public` presentes en `dev` y `staging` y ausentes de esa base; esto no fue una consulta SQL ni una inspección del ledger de production. La evidencia histórica registró 21 tablas públicas. Las dos tablas adicionales corresponden a modelos Backend posteriores: `feed_posts` y `notifications_notification`. Entre `dev` y `staging` no hubo altas/bajas de tablas, pero sí otras diferencias por clasificar. Un `SELECT` de `django_migrations` confirmó **38 filas en cada una** (`dev` y `staging`): 28 del bootstrap, 3 registros de renombre que elevaron el ledger a 31, y luego cinco migraciones de `accounts` más una de `feed` y una de `notifications`, total 38. Los **20 registros de migraciones de apps** (`accounts` 9, `actions` 5, `campaigns` 4, `feed` 1, `notifications` 1) coinciden con los 20 archivos de Backend `dev` SHA `7395cf7252543536091301eefde80f2297c3dab0`; las otras 18 filas son migraciones built-in de Django. `feed.0001_initial` y `notifications.0001_initial` figuran aplicadas el **2026-09-24** en ambos ambientes; se desconoce qué workflow/actor las aplicó ([Infra #9](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Infra/issues/9)). Estos datos no prueban paridad total. La API reportó `written_data_bytes=0` para el periodo desde 2026-09-08; no es auditoría de escritura. Seguimiento: [Infra #9](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Infra/issues/9).

## Mapeo objetivo y controles actuales

| Ambiente | Git / GitHub Environment objetivo | Neon | Situación actual |
| --- | --- | --- | --- |
| Desarrollo | `dev` / `dev` | `dev` | Git branch exige PR, dos aprobaciones, code-owner y check `test`; Environment `dev` sin protecciones |
| Preproducción | `preprod` / `preprod` | `staging` | Git branch exige PR, cero aprobaciones mínimas, code-owner y checks `Enforce promotion chain` + `test`; Environment `preprod` sin protecciones |
| Producción | `main` / `production` | `production` | Git `main` no apareció en la API del 2026-09-24; Environment requiere revisión, permite autoaprobación y solo permite `main` |

El inventario Backend de `37e4809` del 2026-09-10 registró las ramas Git `main` y `test` (y `main` con cuatro workflows de despliegue); la consulta del 2026-09-24 no las encontró. Cuándo y por qué dejaron de aparecer no está verificado. El inventario de Environments del 2026-09-10 solo registró `dev` y `copilot`; `preprod`, `production` y `staging` se observaron el 2026-09-24. No atribuir cambios sin evidencia; investigar la discrepancia antes del corte ([Infra #15](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Infra/issues/15)).

GitHub conserva además el Environment `staging`, que permite la rama Git `staging`; es legacy y no coincide con el mapeo objetivo. La regla de protección de `prod` requiere una aprobación, code-owner y el check `Enforce promotion chain`; esa rama no corresponde al Environment `production`. El Environment `production` tiene gate de revisores con `prevent_self_review=false`; la consulta GraphQL de reglas de protección solo mostró los patrones `dev`, `preprod` y `prod`, no `main`. Esto no satisface todavía un gate de production con separación independiente: configurar/probar la protección de `main` y aprobación no autoaprobable antes de cualquier release. No se cambiaron reglas ni ramas. Antes del corte a `main`, conciliar y deshabilitar de forma verificable cualquier despliegue legacy.

Backend PR [#30](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/pull/30) (revisado en el commit `10cd25f`) propone migraciones dev/preprod después de un test exitoso del SHA exacto de un merge, en serie y revalidando el tip; PR CI usa PostgreSQL local sin secretos Neon. Su ruta separada de producción exige PR preprod→`main` fusionado y `CLOUD_DEPLOYMENT_ENABLED=true`, y usa el migration job de Cloud Run; si `CLOUD_DEPLOYMENT_ENABLED` no es `true` (incluida sin definir), el job no corre; si se activa sin credenciales GCP, el release falla. Sigue en draft y nada de esto está activo en las ramas protegidas. No hay secretos Neon a nivel repo ni en los Environments consultados; org-level no fue verificado. PR [#33](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/pull/33) (seed manual sólo dev) también sigue en draft contra `dev`. El draft [#34](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/pull/34) (verificador) sigue basado en `feat/database-release-workflow` del PR #30; el draft [#99](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/pull/99) (zona horaria) ahora apunta directamente a `dev`. No se fusionaron ni alteraron esos PRs. PR #93 de Entra ID se fusionó en Backend `dev` el 2026-09-22; el runtime desplegado no está verificado.

## Uso seguro del CLI

### Instalación reproducible (solo Infra)

Solo el operador de Infra necesita Neon CLI; Backend y CI local usan PostgreSQL 18. Instalar la versión fijada (`neon@4.16.0`, [`.neon-cli-version`](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Infra/blob/main/neon-db/.neon-cli-version)). Ejecutar desde `neon-db/` del checkout Infra.

```bash
neon link --project-id "$NEON_PROJECT_ID" --branch production --context-file .neon --no-env-pull -y
```

Este vínculo a `production` es únicamente para inventario/lectura; no autoriza cambios de esquema o datos. `.neon` se mantiene ignorado para evitar que un contexto predeterminado de production se propague a otros checkouts.

Usar proyecto y rama explícitos en operaciones. `.neon` y credenciales permanecen fuera del repositorio; `neon env pull` no es requisito de CI ni de desarrollo local.

`--no-env-pull` es deliberado: Neon CLI puede copiar variables como `DATABASE_URL` al entorno local. El login solicita permisos amplios de administración de proyecto/organización y debe usarse solo con autorización explícita. Se guarda fuera del repo en `~/.config/neon/credentials.json` (permiso observado `0600`) y no debe copiarse a repositorios, tickets o logs. Para CLI 4.16.0, `neon endpoints list` no existe; la verificación de endpoints requirió la llamada API GET documentada en el snapshot enlazado arriba. Los IDs de proyecto se obtienen de la consola/credenciales aprobadas, nunca se inventan. `.gitignore` debe excluir `.neon`, `.env`, credenciales y `node_modules`, permitiendo `.env.example`.

## Aceptación

CLI/inventario técnico y documentación local: completo. Suplente, proceso de tres equipos, conexión CI y release path: pendientes. T1 permanece abierto.
