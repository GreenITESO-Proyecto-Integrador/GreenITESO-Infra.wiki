# Propuesta de avance para el 9 de octubre y MVP del 16

Evaluación del **2 de octubre de 2026**, hora de México. **Propuesta pendiente de discusión y priorización con el equipo**: esta página no crea issues, modifica Projects, asigna personas ni convierte objetivos en compromisos aceptados.

El viernes **9 de octubre** es presentación de avance. El viernes **16 de octubre** es Entrega 1/MVP. Los siguientes hitos comunicados son Entrega 2 el **13 de noviembre** y Entrega 3 el **4 de diciembre**; el alcance de cada entrega debe acordarse.

## Capacidad observada y estimación

En las ventanas completas del 18–24 y 25 sep–1 oct, las PR integradas directamente en las ramas por defecto pasaron de 13 a 32: Backend 10 → 22, Frontend 3 → 5 e Infra 0 → 5. Las promociones y una PR anidada no se cuentan como funcionalidad adicional. En la última semana, 28 de los 32 merges se concentran en dos días: el ritmo no es uniforme ni equivale a horas trabajadas.

Frontend presenta el cuello de integración del recorrido QA. Su muestra reciente es de cinco PR y P75 de 4,53 días de calendario entre creación y merge; no es tiempo de programación ni un SLA. Se propone presupuestar **3–4 integraciones acotadas de frontend en siete días**, dentro del rango observado de 3–5, reservando margen para QA. Es juicio operativo, no una predicción estadística ni una equivalencia entre PR y tarea. Las horas disponibles son desconocidas y esa incertidumbre se refleja recortando alcance, sin impedir la estimación.

Fuentes: historial público de [Backend](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/pulls?q=is%3Apr+is%3Amerged), [Frontend](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Frontend/pulls?q=is%3Apr+is%3Amerged), [Infra](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Infra/pulls?q=is%3Apr+is%3Amerged) y [snapshot QA](QA-estado-2026-10-01). Las métricas son una lectura fechada y no se actualizan automáticamente con esos enlaces.

## Resultado demostrable propuesto para el 9

| Nivel | Alcance y aceptación |
| --- | --- |
| Esencial | Build de producción limpio; catálogo → registro de acción sin fotografía desde UI → persistencia y puntos correctos → recarga conserva resultado. Reintento idéntico no duplica registros, puntos, misión ni feed; conflicto de payload y permisos responden de forma controlada. |
| Ampliación condicionada | Inscribirse a campaña → registrar acción elegible → mostrar progreso real. Entra sólo si el núcleo está probado el 6; no se promete un segundo recorrido completo por defecto. |
| Entorno compartido condicionado | Los mismos recorridos desde URL con identidad institucional real, tras aceptar migración/DB, despliegue, HTTPS, Entra y API/CORS. Si los controles no pasan el 7, presentar demo local claramente identificada. |
| Fuera del compromiso base del 9 | Foto/GCS, auditoría completa UI, tienda/canje, amistades, ranking de clanes y ampliación social. El equipo puede volverlos obligatorios, pero entonces debe recortar otro alcance y validar sus dependencias. |

El [hub y video](https://lab.fernandoramos.work/) ya permiten mostrar evidencia del estado probado; su publicación no resuelve las dependencias del entorno compartido del producto.

## Trabajo existente que debe reutilizarse

- Registro/replay/cuota: reconciliar [Backend #101](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/pull/101) y [#139](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/pull/139) en una sola política y aceptar el árbol final. No fusionar dos reglas distintas ni abrir otra solución paralela.
- Identidad/feed: revisar [Frontend #38](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Frontend/pull/38) y conectar con build y permisos del flujo real.
- Notificaciones: reutilizar [Frontend #37](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Frontend/pull/37) y [Backend #133](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/pull/133) cuando entren en el alcance; checks verdes no prueban integración.
- DB/release: conservar el trabajo de [Backend #30](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/pull/30), [#33](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/pull/33) y [#34](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/pull/34), revisiones humanas y aceptación operacional. El ensayo local no sustituye rollout compartido.

Primero reconciliar estados del [Project general](https://github.com/orgs/GreenITESO-Proyecto-Integrador/projects/1), distinguir UI visual de integración aceptada y enlazar la evidencia. Los nuevos drafts de build, registro, auditoría, CRUD y aceptación de demo son candidatos de backlog; **no son cinco entregas obligatorias de esta semana**. Su creación se discutirá antes de modificar GitHub.

## Checkpoints

| Fecha | Decisión observable propuesta |
| --- | --- |
| 2–4 oct | Acordar núcleo y revisores; build limpio y contrato de registro/replay. No se presupone disponibilidad de fin de semana. |
| 5–6 oct | Candidato integrado con API real, permisos y persistencia; decidir si entra campaña/progreso. Recortar si el núcleo no pasa. |
| 7 oct | QA del alcance seleccionado; resolver formato local/compartido según pruebas reales; corregir bloqueantes. |
| 8 oct | Congelar SHA/datos, ensayo conjunto y grabación breve actualizada, con respaldo offline. |
| 9 oct | Presentar comportamiento comprobado y pendientes explícitos. |
| 10–14 oct | Estabilizar ese núcleo y completar requisitos restantes acordados para MVP16, especialmente integración/entorno aceptados. |
| 15 oct | Aceptación y congelación MVP; escalar pendientes incompatibles con entrega. |
| 16 oct | Entrega 1 contra criterios acordados, con evidencia de la versión final. |

## Criterio de candidato listo

Build y checks relevantes verdes en el SHA final; recorrido UI/API real; estado antes/después y recarga; reintento sin duplicación; permisos entre dos usuarios; compañeros capaces de repetir la demo. Si se anuncia nube/Entra/foto, cada componente requiere su propia prueba real. Mantener evidencia versionada y límites explícitos de local, API, UI y nube.

[QA](QA) · [Estado de referencia](QA-estado-2026-10-01).
