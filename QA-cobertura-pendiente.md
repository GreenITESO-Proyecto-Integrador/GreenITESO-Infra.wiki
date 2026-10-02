# Cobertura QA pendiente

Revisión del **2 de octubre de 2026**. Esta página registra escenarios pendientes de aceptación; **no añade resultados a los 31 casos del snapshot original**. [Matriz ejecutada](QA-matriz-2026-10-01) · [Versiones y límites](QA-estado-2026-10-01).

## Inicio de sesión: qué sabemos

La grabación usa usuarios sintéticos y JWT preparados, sin pasar por Microsoft. QA02A prueba rechazo sin credenciales y QA02B una restricción de pantalla; no acreditan login institucional, renovación ni logout. Los tests de Entra usan claves y transporte Graph simulados; el [test frontend de login](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Frontend/blob/1f3fae1faefba90593dae853cd2406307506faae/tests/login.spec.ts#L3) comprueba textos y botón. No sustituyen un recorrido con el proveedor real.

La inspección del código fijado identificó riesgos que requieren reproducción:

- [Frontend dev](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Frontend/blob/1f3fae1faefba90593dae853cd2406307506faae/src/pages/Login/Login.tsx#L49) envía una identidad `mock:<email>` al backend. El [validador Entra](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/blob/b77f5ec34c6c72b2fceb1be84d21ae9388cbc54b/app/green_iteso/accounts/identity/entra.py#L111) exige un JWT verificable en modo Entra. Esa ruta de frontend no acredita un exchange real.
- [Frontend refresh](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Frontend/blob/1f3fae1faefba90593dae853cd2406307506faae/src/lib/auth/session.ts#L99) conserva el nuevo access, pero no el refresh devuelto. El [backend rota y blacklistea refresh](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/blob/b77f5ec34c6c72b2fceb1be84d21ae9388cbc54b/app/green_iteso/settings/base.py#L162). Hay que comprobar dos renovaciones consecutivas desde navegador.
- El menú de logout de dev carece de handler. [Frontend PR40](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Frontend/pull/40) y [PR42](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Frontend/pull/42), abiertos en esta revisión, ya prueban `result.idToken` y borran sesión local al salir; mantienen fallback genérico a mock ante errores y no solucionan el guardado del refresh rotado. Su logout local tampoco acredita revocación de refresh en backend ni salida MSAL.

Estos son hallazgos de inspección, **no nuevos FAIL reproducidos**. Aceptar el candidato final sobre esas PRs evita implementar otra solución paralela. [PR38](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Frontend/pull/38) modifica feed y autoría; no corrige estas rutas. [Backend PR124](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/pull/124) limita mock al entorno local, pero no prueba login cloud.

## Casos de autenticación propuestos

**Todos NOT RUN** en esta ejecución. Los IDs AUTH son propuestas de cobertura, no casos ejecutados ni issues creados.

| ID | Escenario y aceptación | Estado | Prerequisito |
| --- | --- | --- | --- |
| AUTH01 | Navegador limpio → Microsoft institucional → callback → exchange → ruta privada, con usuario y rol correctos | NOT RUN | Tenant, SPA, client IDs, redirect URI y cuenta de prueba autorizados; SHA candidato |
| AUTH02 | Primer login crea perfil; segundo conserva UUID, puntos e historial, sin duplicación | NOT RUN | Dataset autorizado y lectura antes/después |
| AUTH03 | Dos expiraciones de access y dos refresh consecutivos; guardar ambos tokens nuevos y rechazar el refresh viejo | NOT RUN | Entorno aislado y expiración controlada, sin publicar tokens |
| AUTH04 | Logout desde navbar limpia estado, vuelve a login y revoca el refresh de GreenITESO; recarga/back no recuperan estado privado | NOT RUN | Acordar salida GreenITESO/MSAL; no exigir revocación inmediata de access ya emitido si no es su contrato |
| AUTH05 | Recarga y enlace directo conservan sesión válida; refresh inválido conduce a login sin loop y con estado visible | NOT RUN | Navegador con y sin sesión; candidato integrado |
| AUTH06 | Tenant/dominio no admitido, cuenta inactiva o token inválido producen rechazo, sin crear sesión ni fallback engañoso | NOT RUN | Identidades autorizadas o simulaciones negativas explícitas |
| AUTH07 | Cancelación, consentimiento denegado o fallo de Graph/JWKS/red ofrecen recuperación y no muestran éxito aparente | NOT RUN | Outages simulados en entorno aislado; distinguir proveedor real de mock |
| AUTH08 | Roles estudiante/staff/admin coinciden entre UI, perfil y permisos API; cambios de rol no conservan privilegios indebidos | NOT RUN | Roles de prueba autorizados y estado de servidor verificable |
| AUTH09 | Peticiones concurrentes al expirar access no pisan la rotación ni generan loops de 401 | NOT RUN | Entorno aislado y evidencia saneada de resultados |
| AUTH10 | Login desde otro equipo/red sobre URL compartida HTTPS; callback recargable y API/CORS correctos | NOT RUN | Despliegue del producto y configuración Entra real para esa URL |

Orden propuesto para una demo con login real: AUTH01, AUTH03, AUTH04 y AUTH05; después identidad/roles y entorno compartido, con negativos y concurrencia como aceptación adicional. No se publica información personal ni tokens en la evidencia. Un issue cerrado o CI verde no sustituye estas pruebas.

## Otras funciones pendientes de aceptación

| Área | Estado de cobertura | Próxima comprobación |
| --- | --- | --- |
| Fotos/GCS y avatar | El recorrido usa referencias PHOTO sintéticas; no prueba upload real | Tipo/tamaño, permisos del objeto, preview y lectura del auditor |
| Cuota diaria e idempotencia concurrente | QA05B registra replay HTTP 500; cuota, medianoche y concurrencia quedan fuera del recorrido | Reconciliar Backend PR101/139 y aceptar una sola implementación final; coordinar con el trabajo DB existente |
| Perfil, ranking de clanes y paginación | Hay pruebas API parciales y QA08B falla; nuevos PR40/42 de perfil, Frontend41 y Backend140 requieren aceptación | Build, llamadas reales, recarga, privacidad, estados vacíos y paginación del candidato |
| Notificaciones y tiempo real | UI de la grabación usa ejemplos; PR37 frontend y PR133 backend requieren integración | Recepción, reconexión y marcado de lectura reales |
| Amistades y tienda/canje | Backlog/PRs abiertos, sin recorrido probado; no afirmar que son funciones completas listas para QA | Definir alcance y confirmar implementación antes de planificar aceptación |
| Despliegue, migración y recuperación cloud | QA13 NOT RUN; el ensayo DB local tiene procedencia separada | Rollout y smoke del candidato en el destino acordado; mantener coordinación con el responsable DB |

Reutilizar seguimiento existente: [Frontend #1](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Frontend/issues/1), [Backend #4](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/issues/4), [#5](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/issues/5) y [#95](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/issues/95). Cualquier reapertura, issue nuevo o cambio de prioridad se discutirá antes de modificar el backlog.

Esta revisión no ejecutó login institucional ni levantó el producto; no demuestra que otros compañeros no lo hayan probado en sus propios equipos. [QA](QA) · [Plan propuesto](Plan-avance-2026-10-09).
