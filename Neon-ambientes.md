# Ambientes Neon — T3

Verificación: 2026-09-11. Proyecto `cool-mouse-83825858`, PostgreSQL 18, AWS Ohio.

| Ambiente | Rama | Branch ID | Endpoint |
| --- | --- | --- | --- |
| dev | dev | `br-wild-leaf-axhsrol6` | `ep-lively-brook-ax4n0pys` |
| staging | staging | `br-long-band-axwyo7yx` | `ep-withered-cake-axk8vlfi` |
| producción | production | `br-falling-forest-axgavkxc` | `ep-old-salad-axvsz82z` |

Dev y staging se crearon desde production con rango 0.25–1 CU, sin expiración y suspensión global de cinco minutos. Production conserva 0.25–2 CU. El desarrollo local usa PostgreSQL 18 en Docker, independiente de estas ramas.

## Estado actualizado — 2026-09-14

El listado Neon CLI de hoy confirmó exactamente las tres ramas de la tabla.
La evidencia publicada de renombres del 2026-09-12 registró 21 tablas y 31
migraciones en dev/staging, con roles app pooled y migrador directo y grants
verificados. Es evidencia desde contenedores locales, no desde Cloud Run.
[Bootstrap](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Infra/blob/main/neon-db/docs/evidence/neon-schema-2026-09-11.md) ·
[Renombres](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Infra/blob/main/neon-db/docs/evidence/domain-table-names-2026-09-12.md).
No se volvió a ejecutar una migración cloud en esta revisión.

Las ramas de promoción Git son `dev → preprod → prod`. GitHub Environments:
`dev`, `preprod`, `staging`, `production` y `copilot`. No hay rama Git `staging`
ni rama Neon `preprod`. El reusable de despliegue acepta dev/staging/production,
mientras los callers heredados usan preprod/prod; esa correspondencia aún debe
alinearse antes de activar CD. La mera existencia de un Environment no demuestra
que el servicio GCP esté provisionado. PR30 sigue en borrador y los despliegues
continúan opt-in/deshabilitados.

## Trabajo pendiente

- Configuración GCP, Secret Manager y pruebas desde servicios desplegados.
- Autenticación/aislamiento completos entre ambientes y aceptación de production.
- Alinear los nombres de ramas, callers y ambientes; integrar/revisar PR30.
- Ensayo histórico de recuperación (T8), mediciones warm/cold (T6) y coordinación.

El esquema núcleo ya fue aprobado y aplicado en dev/staging. Los seeds de PR33,
las políticas de servicio pendientes y production no se consideran completados.

Para iniciar sin credenciales Neon: [recorrido de Backend](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/blob/dev/docs/database-walkthrough.md).

## Política de ramas y reset

Fernando Ramos (`luci-efe`) es el operador de Infra para crear/eliminar ramas; suplente pendiente. Los desarrolladores usan PostgreSQL local y no necesitan crear ramas Neon. No se automatizan previews por PR en este proyecto Free. Una rama efímera para un ensayo de recuperación requiere objetivo explícito, expiración y evidencia antes de retirarla.

Sólo dev puede resetearse desde staging, con una ventana acordada y aviso a los tres equipos, después de preservar trabajo pendiente. Nunca se resetean staging ni production. No se realizó ningún reset durante estas tareas. Un reset copia datos y roles del origen: antes de reconectar dev, revisar roles específicos, permisos y referencias de credenciales; no reutilizar automáticamente las credenciales heredadas de staging. Las migraciones aprobadas se versionan en Django, no se extraen del estado mutable de una rama cloud.
