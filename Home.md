# GreenITESO Infra

## QA de la entrega final · 24 de noviembre de 2026

Pruebas cruzadas del Equipo 1 sobre identidad, acceso y clanes del Equipo 2. De 30 casos, 25 se aprobaron, 3 fallaron y 2 quedaron parciales.

[Matriz final y pendientes de producción](QA-entrega-final-2026-11-24) · [Hub con capturas y video](https://lab.ferramos.com/)

## QA publicado · 16 de octubre de 2026

Recorrido del **9 de octubre**. [Estado y versiones](QA-estado-2026-10-09) · [Matriz completa](QA-matriz-2026-10-09) · [Resumen por módulo](QA-resumen-2026-10-09) · [Hub y video actualizados](https://lab.ferramos.com/).

279 entradas: 245 PASS, 19 FAIL, 14 NOT RUN y 1 PRIOR VERIFIED. Los fallos incluyen 8 problemas funcionales y 11 tests frontend. Evidencia local con datos sintéticos; no es una nueva prueba del 16 ni una validación de producción. Se conserva arriba la documentación histórica con su fecha original.

Estado revisado el **2026-09-24**. La documentación complementaria revisada para esta actualización está en el [snapshot inmutable del repositorio Infra](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Infra/tree/3f66603fbff2ce3c15f8a58bb966cb289403dbd0/neon-db/docs); esos cambios todavía no están en Infra `main`.

- [Ambientes Neon y CI/CD — T3/T15](Neon-ambientes)
- [Inventario Neon y tooling — T1](Neon-inventario)
- [Flujo de migraciones entre equipos — T10](Flujo-de-migraciones)
- [Cuotas y presupuesto — T6](Neon-cuotas)
- [Recuperación Neon — T8](Recuperacion-Neon)
- [Datos demo para desarrollo local](Datos-demo-locales) (PostgreSQL 18, sin credenciales Neon)
- [Onboarding por carrera y estado de datos demo](Onboarding-y-datos-de-demo) (decisión de opciones, Neon dev y límites del seed)
- [Recorrido local de Backend](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/blob/dev/docs/database-walkthrough.md) (PostgreSQL 18 en Docker, sin credenciales Neon)

El objetivo son tres ambientes: Git/GitHub `dev` → Neon `dev`, `preprod` → `staging` y `main` → `production`. El inventario de Backend del 2026-09-10 registró la rama Git `main` y cuatro workflows de despliegue; la consulta del 2026-09-24 ya no la encontró. El momento y causa del cambio son desconocidos y deben reconciliarse antes de activar el release path ([Infra #15](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Infra/issues/15)). En el corte del 2026-09-24, los borradores Backend [#30](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/pull/30) (migraciones), [#33](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/pull/33) (catálogo/demo), [#34](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/pull/34) (verificador) y [#99](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/pull/99) seguían sin fusionar; consulta GitHub para su estado actual. Esta actualización no autorizó ni ejecutó una migración a production.

Pendientes principales: resolver por qué `main`/`test` no aparecen en la consulta actual; verificar/deshabilitar la ruta `prod` y otros workflows/triggers legacy antes de crear o usar `main`, que debe partir de un commit revisado y contar con protección explícita; cambiar el gate de `production` para impedir autoaprobación (`prevent_self_review=false` hoy); nombrar suplente Neon; configurar secretos aprobados; completar aislamiento negativo de roles; investigar quién/workflow aplicó `feed`/`notifications` a dev/staging el 2026-09-24; hacer un ensayo PITR en rama desechable con datos sintéticos aprobados; resolver decisiones de Producto; configurar/verificar GCP antes de habilitar Cloud Run. En la consulta de PRs del 2026-09-24, Backend #34 sigue basado en el branch de #30 y #99 ahora apunta a `dev`.


## QA y siguiente avance · 2 de octubre de 2026

- [Índice de QA y evidencia](QA) · [Video y hub de evidencia](https://lab.fernandoramos.work/)
- [Snapshot probado del 1 de octubre](QA-estado-2026-10-01): 31 casos, 21 PASS, 8 FAIL, 1 NOT IMPLEMENTED y 1 NOT RUN.
- [Propuesta para el avance del 9 y MVP del 16](Plan-avance-2026-10-09), pendiente de discusión/priorización con el equipo.

El hub es una publicación estática de pruebas locales con datos sintéticos; no demuestra despliegue del producto, acceso Microsoft Entra ni actualización de Neon. La documentación de infraestructura anterior conserva su fecha del 24 de septiembre: sus pendientes y estados históricos deben contrastarse con GitHub antes de operar.

Matriz replicada: [31 casos ejecutados](QA-matriz-2026-10-01) · [Cobertura pendiente, incluido inicio de sesión](QA-cobertura-pendiente). El video principal está disponible a 1.25× (~7:52).
