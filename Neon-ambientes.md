# Ambientes Neon — T3

Verificación: 2026-09-11. Proyecto `cool-mouse-83825858`, PostgreSQL 18, AWS Ohio.

| Ambiente | Rama | Branch ID | Endpoint |
| --- | --- | --- | --- |
| dev | dev | `br-wild-leaf-axhsrol6` | `ep-lively-brook-ax4n0pys` |
| staging | staging | `br-long-band-axwyo7yx` | `ep-withered-cake-axk8vlfi` |
| producción | production | `br-falling-forest-axgavkxc` | `ep-old-salad-axvsz82z` |

Dev y staging se crearon desde production con rango 0.25–1 CU, sin expiración y suspensión global de cinco minutos. Production conserva 0.25–2 CU. El desarrollo local usa PostgreSQL 18 en Docker, independiente de estas ramas.

Las ramas nuevas heredan roles y datos del padre. Aún falta verificar los roles SQL exclusivos por ambiente y sus credenciales; crear ramas no equivale a aislar las credenciales heredadas.

El backend conserva cuatro ramas/workflows antiguos (`dev/test/preprod/prod`), pero no hay evidencia de cuatro despliegues configurados. GitHub muestra `dev` como Environment de aplicación y `copilot` para herramientas. El [PR 30 del backend](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/pull/30) propone alinear el pipeline con dev/staging/production; sigue en borrador y no se ha desplegado en GCP.

La conexión directa de administración a dev se verificó con psql y TLS 1.3. No constituye aceptación de conectividad desde Cloud Run ni de las migraciones de dominio.

## Trabajo pendiente

- Configuración GCP, Secret Manager y pruebas desde los servicios de cada ambiente.
- Roles runtime/migrador y comprobación de aislamiento mediante autenticación real.
- Integración efectiva del pipeline propuesto con las ramas Git: dev → dev, staging → staging, main → production.
- Aplicación del esquema sólo después de revisar y aprobar las decisiones de dominio pendientes.

Para trabajar localmente: [PR 29 y guía de desarrollo](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/pull/29).

Diagrama 5 de Notion: párrafo operativo actualizado con IDs Neon, roles verificados y pendientes GCP el 2026-09-11. El mapeo main → production se conserva según la arquitectura.

## Política de ramas y reset

Fernando Ramos (`luci-efe`) es el operador de Infra para crear/eliminar ramas; suplente pendiente. Los desarrolladores usan PostgreSQL local y no necesitan crear ramas Neon. No se automatizan previews por PR en este proyecto Free. Una rama efímera para un ensayo de recuperación requiere objetivo explícito, expiración y evidencia antes de retirarla.

Sólo dev puede resetearse desde staging, con una ventana acordada y aviso a los tres equipos, después de preservar trabajo pendiente. Nunca se resetean staging ni production. No se realizó ningún reset durante estas tareas. Un reset copia datos y roles del origen: antes de reconectar dev, revisar roles específicos, permisos y referencias de credenciales; no reutilizar automáticamente las credenciales heredadas de staging. Las migraciones aprobadas se versionan en Django, no se extraen del estado mutable de una rama cloud.
