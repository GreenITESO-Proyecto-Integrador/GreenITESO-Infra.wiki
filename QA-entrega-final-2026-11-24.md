# QA de la entrega final · 24 de noviembre de 2026

Pruebas cruzadas del Equipo 1 sobre identidad, acceso y clanes del Equipo 2. Se ejecutaron el 22 y 23 de noviembre de 2026 en hora de CDMX. Esta página registra los resultados presentados el 24.

**30 casos** · **25 aprobados** · **3 fallidos** · **2 parciales**.

[Hub de evidencia](https://lab.ferramos.com/) · [Resultados y capturas por caso](https://lab.ferramos.com/resultados/) · [CSV](https://lab.ferramos.com/resultados.csv) · [Video con capítulos y subtítulos](https://lab.ferramos.com/video/)

[Metodología y uso de IA](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Testing/blob/0710033385b2e5d624bff355efe386fe6d2eaecb/docs/qa-entrega-final-2026-11.md) · [Suite de Playwright y pytest](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Testing/tree/0710033385b2e5d624bff355efe386fe6d2eaecb/release_qa) · [PR #16](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Testing/pull/16)

## Reejecuciones y ambientes

- Local · Python, pytest y Playwright con Chromium y WebKit. Django y PostgreSQL 18.6 en Docker con identidad y datos sintéticos. Revisiones probadas en local: Frontend `7160a5ec`, Backend `33ffa43f` y Testing `a0e7c973`.
- Producción · Se comprobó acceso institucional, rechazo de una cuenta personal, rutas protegidas, perfil, recorridos, búsqueda y operaciones del clan temporal. Se verificó también la salida visible desde el navegador. Las observaciones corresponden al despliegue servido durante las pruebas.
- Reejecución local con varias cuentas · 12 escenarios, ejecutados en dos navegadores. De las 24 ejecuciones, 22 aprobaron y 2 reprodujeron el mismo incumplimiento de T1-09. [Resultados del caso](https://lab.ferramos.com/resultados/#T1-09) · [Reejecución en el video a 8:16](https://lab.ferramos.com/video/#t=496)

## Hallazgos y parciales

| Caso | Estado | Hallazgo |
| --- | --- | --- |
| [T1-09](https://lab.ferramos.com/resultados/#T1-09) | Fallido | Los puntos históricos se conservaron. Se eliminó la fila de membresía al abandonar el clan y el criterio pide conservarla inactiva. |
| [T1-12](https://lab.ferramos.com/resultados/#T1-12) | Fallido | La galería mostró la insignia ganada. La API de perfil devolvió nivel nulo y una lista vacía de insignias. |
| [T1-15](https://lab.ferramos.com/resultados/#T1-15) | Parcial | El recorrido completó los cinco pasos con varias campañas en local y al repetirlo desde el menú en producción. En local con cero o una campaña faltó Finalizar. |
| [T1-18](https://lab.ferramos.com/resultados/#T1-18) | Parcial | La API local aceptó y retiró la imagen. El editor de líder carecía de un control de subida y el detalle carecía de URL de lectura. |
| [T1-20](https://lab.ferramos.com/resultados/#T1-20) | Fallido | El menú cerró la sesión visible. La traza local no mostró una llamada al servicio de invalidación, que aprobó sus pruebas directas. |

## Validaciones pendientes en producción

Con otra cuenta ITESO quedan por probar el ingreso, solicitudes, canje de un código vigente, transferencia y expulsión, abandono y reingreso, y la visibilidad y los avisos desde el otro rol. Para validar la caducidad se necesita además esperar la vigencia de 48 horas. El alta de una cuenta nueva, los roles de Microsoft, el rechazo de cuentas laborales o escolares externas, el almacenamiento del avatar del clan y la invalidación del servidor conservan sus límites en el informe.

## Matriz

| Caso | Escenario | Resultado |
| --- | --- | --- |
| [T1-01](https://lab.ferramos.com/resultados/#T1-01) | Inicio institucional y sesión al recargar | Aprobado |
| [T1-02](https://lab.ferramos.com/resultados/#T1-02) | Protección de rutas y salida visible del navegador | Aprobado |
| [T1-03](https://lab.ferramos.com/resultados/#T1-03) | Dos renovaciones consecutivas de sesión | Aprobado |
| [T1-04](https://lab.ferramos.com/resultados/#T1-04) | Restricción de operaciones administrativas | Aprobado |
| [T1-05](https://lab.ferramos.com/resultados/#T1-05) | Onboarding y asignación institucional | Aprobado |
| [T1-06](https://lab.ferramos.com/resultados/#T1-06) | Crear y seleccionar un clan público | Aprobado |
| [T1-07](https://lab.ferramos.com/resultados/#T1-07) | Solicitudes, invitaciones y permisos de un clan privado | Aprobado |
| [T1-08](https://lab.ferramos.com/resultados/#T1-08) | Avatar persistente con perfil privado | Aprobado |
| [T1-09](https://lab.ferramos.com/resultados/#T1-09) | Atribución de puntos y abandono del clan | Fallido |
| [T1-10](https://lab.ferramos.com/resultados/#T1-10) | Transferencia, expulsión y disolución | Aprobado |
| [T1-11](https://lab.ferramos.com/resultados/#T1-11) | Notificaciones generadas por cambios de clan | Aprobado |
| [T1-12](https://lab.ferramos.com/resultados/#T1-12) | Perfil ecológico, preferencias e insignias | Fallido |
| [T1-13](https://lab.ferramos.com/resultados/#T1-13) | Rechazo de una cuenta personal en Microsoft | Aprobado |
| [T1-14](https://lab.ferramos.com/resultados/#T1-14) | Límites de clanes privados y búsqueda paginada | Aprobado |
| [T1-15](https://lab.ferramos.com/resultados/#T1-15) | Recorridos guiados de bienvenida | Parcial |
| [T1-16](https://lab.ferramos.com/resultados/#T1-16) | Perfil y clanes en el despliegue de producción | Aprobado |
| [T1-17](https://lab.ferramos.com/resultados/#T1-17) | Edición de clan, revocación y campañas visibles | Aprobado |
| [T1-18](https://lab.ferramos.com/resultados/#T1-18) | Avatar del clan | Parcial |
| [T1-19](https://lab.ferramos.com/resultados/#T1-19) | Roles y ciclo de vida de cuentas | Aprobado |
| [T1-20](https://lab.ferramos.com/resultados/#T1-20) | Cierre de sesión del navegador y del servidor | Fallido |
| [T1-21](https://lab.ferramos.com/resultados/#T1-21) | Recuperación del registro inicial | Aprobado |
| [T1-22](https://lab.ferramos.com/resultados/#T1-22) | Recuperación segura de una sesión expirada | Aprobado |
| [T1-23](https://lab.ferramos.com/resultados/#T1-23) | Avatar de miembro público a privado en el clan | Aprobado |
| [T1-24](https://lab.ferramos.com/resultados/#T1-24) | Notificación de clan en vivo y lectura persistente | Aprobado |
| [T1-25](https://lab.ferramos.com/resultados/#T1-25) | Cambio de nickname y cobro de puntos | Aprobado |
| [T1-26](https://lab.ferramos.com/resultados/#T1-26) | Desactivación y reactivación de cuenta | Aprobado |
| [T1-27](https://lab.ferramos.com/resultados/#T1-27) | Moderación y filtros del directorio de usuarios | Aprobado |
| [T1-28](https://lab.ferramos.com/resultados/#T1-28) | Filtros y separación del historial personal | Aprobado |
| [T1-29](https://lab.ferramos.com/resultados/#T1-29) | Caducidad de una invitación de clan | Aprobado |
| [T1-30](https://lab.ferramos.com/resultados/#T1-30) | Reingreso después de abandono o expulsión | Aprobado |
