# QA y evidencia de GreenITESO

[Acceso alternativo al hub y video](https://greeniteso-qa-lab-current.lfernando-rramos.workers.dev/) si el DNS de tu red todavía no resuelve `lab.ferramos.com`.

## Revisión de publicación, backlog y PRs · 19 de octubre de 2026 (CDMX)

- El hub está accesible: la página devolvió HTTP 200 y el MP4 respondió HTTP 206 a una petición por rango; el PDF y el snapshot JSON devolvieron HTTP 200. Esto verifica la entrega de archivos estáticos, no el producto GreenITESO.
- El hub sigue describiendo la ejecución del 9 de octubre, publicada el 16. No se repitió el recorrido de la aplicación en esta revisión; las cifras y fallos abajo siguen siendo evidencia fechada del 9 de octubre.
- Los heads consultados fueron Backend `d4394d0`, Frontend `0af133e` e Infra `be85433`. El Backend documenta el despliegue Cloud Run como opt-in; la última lectura registrada en esa guía encontró `CLOUD_DEPLOYMENT_ENABLED` sin configurar el 1 de octubre. No se encontró evidencia aquí de despliegue nuevo del producto.
- En el GitHub Project **GreenITESO** (#1), DB T1, T4–T6 y T9–T16 siguen en **In progress**; T2, T3, T7 y T8 están en **Done**. El pipeline de migraciones de despliegue es T15 y sigue sin cerrar. [Abrir T15](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Infra/issues/15) · [Flujo de tres equipos T10](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Infra/issues/10).
- La política P10 sí aparece ratificada en los documentos actuales de [Infra](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Infra/blob/be854337bd5a74e81eb891b81bc3924cd801843f/neon-db/docs/database-workflow.md) y [Backend](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/blob/d4394d0cb277e93cb07389b1534e5bf4d0c87cfa/docs/core-schema-draft.md): día local `America/Mexico_City`, los envíos rechazados consumen el límite y el límite semanal se difiere. P11 sigue pendiente. El ticket T14 y la página ERD de Notion aún muestran preguntas anteriores; sigue pendiente la prueba de corte de medianoche indicada en T14.
- PRs Backend abiertos al revisar: [#192](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/pull/192) tiene cambios solicitados; [#194](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/pull/194) y [#195](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/pull/195) requieren revisión; [#159](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/pull/159) también conserva cambios solicitados. No había PRs abiertos en Frontend ni Infra.
- Hallazgos de revisión: #192 agrega la ruta de carga en Backend, pero entrega una URL directa de GCS; la configuración de Infra describe el bucket como privado y con acceso uniforme, por lo que falta comprobar/implementar una vía de lectura autorizada antes de mostrar la imagen ([módulo de bucket](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Infra/blob/be854337bd5a74e81eb891b81bc3924cd801843f/modules/storage/main.tf)). #194 incluye una migración que elimina `accounts_friendship`; confirmar retención/exportación de filas antes de aplicarla en un ambiente compartido. #195 quita el bypass global de ADMIN de permisos de clan, mientras #159 todavía contiene un caso de prueba de expulsión por ADMIN; alinear ese contrato y revalidar ambos cambios juntos.
- La propuesta de protocolo de peer testing está en [GreenITESO-Testing PR #1](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Testing/pull/1). Está marcada como propuesta y requiere acuerdo de los tres equipos.

Esta revisión no ejecutó pruebas de aplicación, migraciones ni cambios en Neon. Antes de mostrar una nueva afirmación de funcionamiento, ejecutar y documentar los casos sobre los SHAs actuales. La guía de despliegue de Backend y el estado del Project son fuentes operativas; no convertir el snapshot histórico en una aceptación actual.

Última ejecución publicada: **9 de octubre de 2026**. Publicación: **16 de octubre de 2026**.

- [Estado, versiones y límites](QA-estado-2026-10-09)
- [Matriz completa de 279 entradas](QA-matriz-2026-10-09) · [Resumen por módulo](QA-resumen-2026-10-09) · [8 fallos funcionales](QA-pendientes-2026-10-09)
- [Hub actualizado y video de 7:13](https://lab.ferramos.com/) · [Resultados con filtros](https://lab.ferramos.com/matrix.html)

245 PASS, 19 FAIL, 14 NOT RUN y 1 PRIOR VERIFIED. Los FAIL incluyen 8 fallos funcionales y 11 tests frontend. 697 tests backend aprobados; build frontend correcto. Esta evidencia local no certifica despliegue ni funcionamiento del producto del 16 de octubre.

## Archivo del 1 de octubre de 2026

El [hub de evidencia](https://lab.fernandoramos.work/) reúne video en español, capítulos, clips de escenarios, resultados y respuestas seleccionadas de pruebas. Es una publicación estática de evidencia, independiente de la aplicación GreenITESO: poder abrir ese sitio no demuestra despliegue del backend, actualización de Neon ni acceso institucional al producto.

## Recorridos registrados

| Fecha del recorrido | Código probado | Evidencia |
| --- | --- | --- |
| 1 oct 2026 | Backend b77f5ec · Frontend 1f3fae1 · Infra 30825da | [Snapshot y resultados](QA-estado-2026-10-01) · [Video](https://lab.fernandoramos.work/video/greeniteso-estado-actual.mp4) |

La fecha identifica cuándo se evaluó el producto; la evidencia se publicó el 2 de octubre. Un nuevo merge no actualiza automáticamente esos resultados: requiere una ejecución con su propio SHA y procedencia.

## Matriz y cobertura

- [Matriz completa de los 31 casos](QA-matriz-2026-10-01), con expectativa, resultado, capa, rol y evidencia.
- [Cobertura pendiente](QA-cobertura-pendiente): login Entra, refresh, logout y otras áreas, separadas de resultados ejecutados.

El video principal se publicó también como edición **1.25× de unos 7:52**, con tono de voz conservado y capítulos/subtítulos ajustados. La edición cambia el ritmo de presentación; no cambia resultados ni revisiones del producto.

## Cómo usar la evidencia

1. Abrir el video o un clip para observar el escenario.
2. Consultar el caso en la tabla QA y su evidencia, distinguiendo interfaz, API, persistencia y nube.
3. Relacionar el fallo con el issue y la implementación existente antes de duplicar trabajo.
4. Repetir los casos afectados sobre la versión candidata y conservar resultados nuevos; no reemplazar una falla histórica por una suposición de corrección.

PASS significa que ese escenario cumplió su expectativa en el entorno descrito. No garantiza toda la historia, concurrencia ni aceptación operacional. FAIL identifica un incumplimiento observado; NOT IMPLEMENTED y NOT RUN indican ausencia de implementación y de ejecución, respectivamente.

## Próximo checkpoint

[Propuesta para avance del 9 y MVP del 16 de octubre](Plan-avance-2026-10-09). El plan es una propuesta de alcance, pendiente de acordar con el equipo; no crea tareas ni asigna compromisos humanos.

Las pruebas compartidas usan datos sintéticos. No se incluyen conversaciones de WhatsApp, sesiones de acceso, credenciales ni inventario interno de operadores. La narración sintética en español fue aprobada por Fernando.
