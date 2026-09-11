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
