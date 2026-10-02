# QA y evidencia de GreenITESO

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
