# Flujo de migraciones — T10

Actualizado 2026-09-14. Django (modelos y archivos de migración versionados) es
la fuente del esquema. Cada desarrollador usa PostgreSQL local; Git comparte
código, no filas de datos. Infra no ejecuta makemigrations durante un despliegue.

1. Coordinar dueño por app: E2 accounts, E1 actions, E3 campaigns. Cambios de
   tablas ajenas requieren revisión del equipo dueño.
2. Modificar modelo, generar migración local, revisar dependencias y conservar
   ambos archivos juntos. No reescribir ni borrar migraciones ya compartidas.
3. Probar base vacía y actualización desde la revisión anterior, datos existentes,
   `make makemigrations-check` y `make test`.
4. Ante hojas en conflicto: coordinar y revisar ambas operaciones; crear merge
   sólo si son compatibles. No usar `--fake` para ocultar divergencias.
5. Compartir mediante PR revisado y CI verde. Cada checkout actualizado ejecuta
   `make migrate`. La promoción Git no mueve datos ni migra Neon por sí sola.

[Guía completa y checklist](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/blob/dev/docs/database-development.md) ·
[Ejercicio para clase](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/blob/dev/docs/database-walkthrough.md) ·
[Simulacro de conflicto](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/blob/dev/docs/migration-conflict-rehearsal.md).

El ejercicio temporal incluye su reversión local y requiere conservar modelo,
migración y esquema coordinados. No es un cambio aprobado de catálogo/producción.
CI prueba PostgreSQL temporal. La tarea de migración previa a Cloud Run de
[PR30](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/pull/30)
sigue propuesta, pendiente de configuración, integración y pruebas reales.

T10 mantiene pendiente comunicar y confirmar este flujo con los tres equipos.
La documentación publicada y el video preparado no equivalen a esa aceptación.
