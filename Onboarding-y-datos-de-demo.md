# Onboarding por carrera y estado de datos demo

Actualizado el **20 de octubre de 2026 (UTC)**. Esta página distingue la opción de producto para el onboarding de un catálogo institucional oficial y del conjunto sintético de Neon `dev`.

## Selección de carrera

Para el alta se confirmaron estas opciones:

- Ingeniería en Desarrollo de Software
- Ingeniería en Sistemas Computacionales
- Ingeniería en Mecatrónica
- Ingeniería en Ciberseguridad

La persona usuaria declara su carrera. El correo con dominio ITESO no la verifica. Backend [#163](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/issues/163) registra la lista y el flujo de onboarding. El perfil ya dispone del campo `career` y de una relación de clan institucional, así que esta primera versión no requiere por sí misma una migración; el endpoint existente todavía acepta texto libre y debe validar la lista del lado del servidor.

Esta lista representa el alcance confirmado para la experiencia del proyecto. No es evidencia de ratificación de un catálogo oficial de ITESO. Infra [#11](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Infra/issues/11) permanece abierto para mantener versionado y validar los datos de catálogo.

## Neon dev: estado observado

La lectura de conteos del **20 de octubre de 2026** encontró en la rama `dev`:

| Datos sintéticos | Conteo |
| --- | ---: |
| Usuarios / perfiles | 20 / 20 |
| ActionLog | 24 |
| Categorías / acciones | 4 / 6 |
| Campañas / misiones | 4 / 5 |
| Clanes institucionales | 3 |

Los perfiles aún usan `DEMO-CAREER-01`, `DEMO-CAREER-02` y `DEMO-CAREER-03`. Los clanes institucionales tienen nombres genéricos de demo. Esta consulta fue agregada; no se leyeron datos personales. No se escribió en Neon.

## Por qué el seed necesita una reconciliación

El fixture que está fijado en el despliegue actual tiene `institutional_clans: []`. El seed compartido creó tres clanes placeholder y sus perfiles. Los 24 logs deterministas comprueban el clan institucional como parte de su identidad; el seed tampoco actualizaba automáticamente los perfiles existentes. Cambiar solo el fixture dejaría carreras antiguas y haría fallar un rerun.

El candidato está publicado como Backend [PR #196](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/pull/196), basado en `d4394d0cb277e93cb07389b1534e5bf4d0c87cfa`. Valida los IDs sintéticos, actualiza clanes, perfiles, membresías y referencias de logs, conserva los totales de puntos, serializa ejecuciones concurrentes y falla ante estados editados o parciales. También bloquea los registros relevantes en un orden compatible con auditorías, onboarding y cambios de liderazgo en clanes. La revisión independiente y el pase adversarial aprobaron el candidato. La suite focalizada pasó 33 pruebas en dos corridas independientes sobre PostgreSQL 18 efímero. Ruff check/format, `compileall`, parseo del fixture y `git diff --check` también pasaron. Todos los checks de GitHub CI están verdes: pruebas Django, Pylint, Ruff y título convencional. El PR sigue abierto y requiere revisión humana. El SHA-256 del fixture candidato es `e49c181ab09034ad5621abaf7d613f5178881a409278454434bf8a6f941c63aa`.

El PR está abierto y el cambio todavía no está fusionado ni desplegado. Antes de refrescar Neon dev se debe integrar el código, actualizar el secreto/configuración `NEON_DEV_SYNTHETIC_CATALOG_SHA256` del despliegue dev y verificar el destino una vez más. No se deben ejecutar estas operaciones en staging ni producción. No se modificó Neon durante esta revisión.

El seguimiento está en Infra [#12](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Infra/issues/12). La lectura actual no confirma despliegue del producto ni cambios en el resto de ambientes.
