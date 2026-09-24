# T6 — Plan, cuotas y presupuesto del piloto

Verificado **2026-09-24**. La documentación complementaria revisada está en el [snapshot inmutable de Infra](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Infra/blob/3f66603fbff2ce3c15f8a58bb966cb289403dbd0/neon-db/docs/neon-cuotas.md). Los límites y contadores se citan abajo; **los escenarios de uso son hipótesis, no mediciones**. Ticket: [Infra #6](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Infra/issues/6).

## Plan y límites actuales

GreenITESO indica `free_v3`, región AWS Ohio (`us-east-2`), PostgreSQL 18. Los límites Free publicados por Neon incluyen 100 CU-h/proyecto/mes, 10 ramas/proyecto, hasta 2 CU, 0.5 GB de almacenamiento por proyecto, 5 GB/mes de transferencia pública, hasta 6 h de PITR (limitado además a 1 GB de cambios) y **1 día de historial UI de métricas**. Fuente: [planes actuales de Neon](https://neon.com/docs/introduction/plans). Consultar [precios](https://neon.com/pricing) antes de presupuestar.

El proyecto tiene 3 ramas (`dev`, `staging`, `production`). La API reportó al **2026-09-24 17:38 UTC**: 33,783,808 bytes de tamaño de almacenamiento sintético (`synthetic_storage_size`, ~32.2 MiB), 1,859,723 bytes de transferencia, 23,360 s de actividad, 6,274 s de cómputo y `written_data_bytes=0`. Periodo reportado: 2026-09-08 13:36:31 UTC a 2026-10-01 00:00 UTC. Son contadores API, no mediciones de latencia.

La configuración observada el 2026-09-11 fijaba `dev` y `staging` en 0.25–1 CU y `production` en 0.25–2 CU. Revalidar límites de compute antes de reutilizar el escenario; autoscaling hasta 2 CU consume rápidamente el presupuesto compartido.

**Discrepancia:** la API reporta `written_data_bytes=0` para un periodo iniciado el 2026-09-08, pero la evidencia registra migraciones SQL en `dev`/`staging` el 2026-09-11 y `feed.0001_initial`/`notifications.0001_initial` fueron aplicadas el **2026-09-24** según sus timestamps. Se desconoce el actor/workflow que las aplicó ([Infra #9](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Infra/issues/9)). No interpretar ese contador como auditoría de escrituras; aclarar el valor con Neon antes de incorporarlo a alertas o presupuestos.

Free suspende computes tras unos cinco minutos de inactividad. La configuración API `suspend_timeout_seconds=0` significa usar el default del plan. La ventana observada de PITR es 6 h y no equivale a snapshots archivales. No se configuró un snapshot schedule verificado ni se ejecutó restore/PITR.

La documentación vigente de planes de Neon indica 1 día de historial UI de métricas para Free; este proyecto es `free_v3`. Confirmar la retención visible y guardar observaciones fuera del dashboard para comparar periodos.

## Escenarios y protocolo

Estimación ilustrativa del piloto (100 usuarios, desarrollo local fuera de Neon): `CU-h = CU promedio × horas activas`. Dev: 4 h/día × 20 días × 0.25 CU = 20 CU-h; staging: 2 × 12 × 0.25 = 6; production: 4 × 20 × 0.25 = 20. Total base 46 CU-h; reserva del 25% = 57.5 CU-h. Añadir tiempo despierto tras consultas (hasta cinco minutos por sesión) si no está contado.

Sensibilidad: mismas 184 horas a 0.5 CU = 92 CU-h (115 con reserva); tres computes 24/7 durante 30 días a 0.25 CU = 540 CU-h; uno activo todo el mes = 180. A 0.25 CU, 100 CU-h dan 400 horas-compute agregadas. Polling/keep-alive puede impedir suspensión.

Hipótesis iniciales: no más de 100 MB por ambiente (300 MB total, no predicción); medir índices/tablas tras seed y uso. Mantener evidencia fotográfica fuera de PostgreSQL. Transferencia SQL estimada: 100 usuarios × 20 peticiones/día × 30 días × 20 KB = 1.2 GB; añadir 0.8 GB de margen para un objetivo preliminar de 2 GB/mes. Ejemplo de riesgo: 100 usuarios, 8 h/día × 20 días, polling cada 30 s y 2 KB por sondeo = 3.84 GB solo en polling. SQL transferido no se infiere del tamaño JSON HTTP.

Umbrales propuestos, no alertas instaladas: revisar si proyección mensual >80 CU-h o >4 GB, storage >400 MB, o P95 caliente/frío >500 ms (NFR-PERF-01). No declarar cumplimiento usando solo mediciones calientes. Reducir polling/trabajo cloud y usar PostgreSQL local; cualquier upgrade requiere decisión presupuestaria. Nunca borrar históricos ni resetear staging/production para ahorrar cuotas. Al agotar cómputo o transferencia, Free puede suspender el compute hasta el siguiente periodo o un upgrade; alcanzar el tope de almacenamiento bloquea operaciones que aumenten datos. Decidir antes de llegar al límite.

Cuando exista runtime: medir Cloud Run y Neon por separado con la imagen de piloto y rol app por pooler. Una consulta trivial no demuestra P95 de aplicación. Warm: calentar documentadamente y recoger ≥100 muestras. Cold: ≥30 arranques independientes después de confirmar suspensión Neon (>5 min sin consultas), anotando estado frío/caliente de Cloud Run; no contar solicitudes posteriores del mismo arranque como nuevas muestras cold. Registrar región, commit, dataset, errores, timeouts, P50/P95; ordenar muestras y calcular posición `ceil(0.95 × n)`. No descartar errores ni registrar tokens, URLs con contraseña o datos personales. Pocos datos son evidencia inicial, no garantía estadística. Región Cloud Run y latencia siguen sin verificar; hoy no hay mediciones de runtime.

Revisión semanal propuesta (sin automatización): Fernando Ramos (`luci-efe`) es el responsable actualmente asignado a T6; suplente pendiente y rotación por sprint por acordar. Registrar consumo/proyección, cómputo, almacenamiento, transferencia, ramas y riesgos, anotando días activos para no extrapolar una semana ociosa; añadir latencias en frío/caliente cuando exista staging y acordar el siguiente responsable con fecha.

## Pruebas pendientes

- Medir Cloud Run + Neon staging (warm/cold, región y p95) cuando GCP/runtime estén configurados.
- Hacer ensayo PITR en rama desechable y documentar RPO/RTO; no escribir en production.
- Formalizar el monitoreo semanal (T16) y actuar antes de agotar cuotas.

Hipótesis de transferencia **de resultados SQL desde Neon**, no tamaño de respuestas HTTP: 100 usuarios × 20 peticiones/día × 30 días × 20 KB agregados de resultados SQL por petición = **1.2 GB/mes**. Reservar 0.8 GB para dev/staging, verificaciones y sobrecarga da un objetivo inicial de **2 GB/mes**. Consultas extra de ORM, joins, polling o filas innecesarias invalidan este supuesto.

Ejemplo de riesgo: 100 usuarios conectados 8 h/día durante 20 días, polling cada 30 s y 2 KB SQL por sondeo producirían **3.84 GB** solo por polling. Medir transferencia real y limitar sondeo a sesiones activas; no inferir tráfico de DB directamente del tamaño de JSON HTTP.

## Riesgos, umbrales propuestos y plan B

Los umbrales siguientes son una propuesta operativa para el piloto, no alertas ya instaladas.

| Riesgo / disparador | Acción antes de agotar la cuota |
| --- | --- |
| Proyección mensual >80 CU-h o >4 GB transferidos | Revisar polling, consultas repetidas, sesiones cloud y autoscaling; mover trabajo de desarrollo a Postgres local. Si el uso legítimo no cabe, solicitar aprobación de presupuesto para Launch |
| Almacenamiento >400 MB o crecimiento proyectado por encima de 500 MB | Medir tablas/índices y ramas; limpiar solo datos sintéticos o ramas efímeras autorizadas. Nunca resetear staging/production ni perder histórico para ahorrar |
| Incidente descubierto fuera de la ventana de restore | T8 debe probar recuperación con datos y documentar RPO/RTO. Si seis horas son insuficientes, acordar respaldo adicional o plan con mayor retención antes del piloto |
| P95 frío o caliente >500 ms | Medir Cloud Run y Neon por separado, revisar región/consultas y costo de mantener compute disponible en un plan compatible; no declarar cumplimiento usando solo mediciones calientes |
| CI/CD de cuatro etapas frente a tres acordadas | Corregir el mapeo de despliegue antes de ramas/secretos; no crear una cuarta rama como solución implícita |

Free puede suspender compute al agotar cómputo o transferencia hasta el siguiente periodo o upgrade; alcanzar almacenamiento también bloquea operaciones que lo aumenten. No esperar a alcanzar el 100% para decidir. Cualquier upgrade requiere una decisión de presupuesto; no se contrató ninguno.

Región: Neon está en AWS Ohio; **región real de Cloud Run pendiente de verificación**. No se midió latencia desde este Mac como sustituto de staging. GCP y AWS son proveedores distintos aunque las regiones estén próximas.

## Prueba pendiente desde staging

Prerequisitos: T3/T4/T5, esquema T9a, datos representativos y despliegue staging. Usar rol app por pooler y la misma imagen/configuración que el piloto.

1. Registrar fecha, commit/imagen, región Cloud Run, rama/compute Neon, tamaño de compute y dataset. No registrar tokens, URLs con contraseña ni datos personales.
2. Medir por separado conexión/consulta DB desde Cloud Run y tiempo HTTP del flujo representativo. El tiempo de una consulta trivial no demuestra el P95 de la aplicación.
3. **Warm:** verificar ambos servicios activos, hacer calentamiento documentado y recoger al menos 100 muestras con carga definida.
4. **Cold:** verificar inactividad/suspensión de Neon antes de cada muestra; esperar más de cinco minutos sin consultas y comprobar estado. Registrar también si Cloud Run estaba frío o caliente. Recoger al menos 30 arranques independientes; no contar solicitudes posteriores del mismo arranque como cold.
5. Calcular P95 por grupo ordenando muestras y tomando posición `ceil(0.95 × n)` (índice desde 1). Registrar n, errores, timeouts, mediana y P95; no ocultar errores quitándolos del resultado.
6. Comparar cada grupo con NFR-PERF-01 (P95 ≤500 ms). Un n pequeño se reporta como evidencia inicial, no como garantía estadística. Adjuntar evidencia a T6 una vez autorizada su publicación.

| Fecha | Región Cloud Run | Commit/dataset | Estado Cloud Run/Neon | n | Errores | P50 | P95 | Resultado |
| --- | --- | --- | --- | ---: | ---: | --- | --- | --- |
| Pendiente | No verificada | Pendiente | Warm | — | — | — | — | No medido |
| Pendiente | No verificada | Pendiente | Cold | — | — | — | — | No medido |

## Revisión semanal (a formalizar en T16)

Responsable inicial de seguimiento: **Fernando Ramos (`luci-efe`)**, actual asignado del ticket. Suplente pendiente. Rotación por sprint por acordar; no se creó una automatización.

- Registrar consumo del periodo, horas-compute, storage, transferencia y número de ramas.
- Proyectar cierre de mes y comparar con los umbrales, anotando días efectivos de actividad para no extrapolar una semana ociosa como piloto representativo.
- Registrar resultados warm/cold y fallos de conexión/migración cuando el servicio de staging esté desplegado.
- Nombrar siguiente responsable y anotar acción con fecha si hay riesgo.

## Estado de aceptación

- [x] Plan, versión, región Neon y cuotas contrastados con consola/API y documentación oficial.
- [x] Presupuesto explícito para tres ramas, sensibilidad y plan B documentados.
- [ ] Región Cloud Run y latencia desde staging verificadas.
- [ ] Evidencia de mediciones warm/cold registrada.
- [x] Publicación en [wiki](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Infra/wiki/Neon-cuotas); habilitado tras hacer público el repositorio por decisión del usuario.

T6 permanece abierto: no confundir el inventario temprano con las pruebas del piloto.
El inventario de límites está documentado, pero no existen mediciones del runtime staging.
