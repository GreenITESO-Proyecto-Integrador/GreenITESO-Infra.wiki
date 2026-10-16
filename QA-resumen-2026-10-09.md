Publicado el 16 de octubre de 2026. [Entorno y límites](QA-estado-2026-10-09) · [Hub](https://lab.ferramos.com/).

# GreenITESO · Resumen para el equipo

9 de octubre de 2026 · Versión local con datos sintéticos.

Se recorrieron las 17 rutas en escritorio y móvil. Hay 8 fallos funcionales confirmados. Las 697 pruebas del backend aprobaron; la suite frontend tuvo 69 aprobadas y 11 fallidas. Visitar una pantalla no demuestra todos sus controles.

## Acceso y sesión · Verificación parcial

El ingreso institucional y la continuidad de la sesión del usuario.

**Qué quedó comprobado**

- El ingreso con Microsoft quedó validado en una grabación anterior del mismo día.
- Las rutas internas redirigen al login cuando no hay sesión.

**Qué falta completar o verificar**

- La segunda renovación de sesión falla y cierra el acceso.
- Repetir el ingreso institucional completo en las revisiones actuales.

Pruebas: [QA35A](https://lab.ferramos.com/matrix.html?case=QA35A), [QA16G](https://lab.ferramos.com/matrix.html?case=QA16G), [GUARD-02](https://lab.ferramos.com/matrix.html?case=GUARD-02).

## Inicio y dashboard · Pantalla comprobada

La entrada a la aplicación y el resumen de participación.

**Qué quedó comprobado**

- La página de inicio se muestra en escritorio y móvil.
- La navegación permite acceder a las secciones del proyecto.

**Qué falta completar o verificar**

- Completar y comprobar las métricas dinámicas de impacto.
- Los cambios de dashboard en PRs abiertos aún no están integrados.

Pruebas: [QA14](https://lab.ferramos.com/matrix.html?case=QA14), [ROUTE-02-D](https://lab.ferramos.com/matrix.html?case=ROUTE-02-D), [ROUTE-02-M](https://lab.ferramos.com/matrix.html?case=ROUTE-02-M), [GAP-13](https://lab.ferramos.com/matrix.html?case=GAP-13).

## Acciones y puntos · Integración pendiente

Registrar una acción sustentable y acreditar sus puntos.

**Qué quedó comprobado**

- El catálogo carga acciones y puntos del servicio.
- Por API, el registro, los límites diarios y la protección contra duplicados funcionan.
- Aprobar una evidencia suma puntos; revocar la aprobación los descuenta.

**Qué falta completar o verificar**

- El formulario de la pantalla no envía el registro al servicio.
- La bandeja de acciones pendientes devuelve un error al cargar.
- Comprobar la carga real de fotografías.

Pruebas: [QA03](https://lab.ferramos.com/matrix.html?case=QA03), [QA04](https://lab.ferramos.com/matrix.html?case=QA04), [QA05A](https://lab.ferramos.com/matrix.html?case=QA05A), [QA05B](https://lab.ferramos.com/matrix.html?case=QA05B), [QA25C](https://lab.ferramos.com/matrix.html?case=QA25C), [QA06C](https://lab.ferramos.com/matrix.html?case=QA06C), [QA06D](https://lab.ferramos.com/matrix.html?case=QA06D), [QA06E](https://lab.ferramos.com/matrix.html?case=QA06E), [GAP-03](https://lab.ferramos.com/matrix.html?case=GAP-03).

## Misiones y campañas · Flujos comprobados

Crear retos, participar y revisar propuestas de la comunidad.

**Qué quedó comprobado**

- El administrador crea y edita campañas con misiones desde la pantalla.
- El estudiante envía propuestas; el administrador las aprueba o rechaza con un motivo.
- Las campañas privadas se crean con permisos del líder del clan.

**Qué falta completar o verificar**

- Comprobar el ciclo programado completo de una campaña en el entorno compartido.

Pruebas: [QA26A](https://lab.ferramos.com/matrix.html?case=QA26A), [QA26B](https://lab.ferramos.com/matrix.html?case=QA26B), [QA26C](https://lab.ferramos.com/matrix.html?case=QA26C), [QA27A](https://lab.ferramos.com/matrix.html?case=QA27A), [QA27B](https://lab.ferramos.com/matrix.html?case=QA27B), [QA27E](https://lab.ferramos.com/matrix.html?case=QA27E), [QA27F](https://lab.ferramos.com/matrix.html?case=QA27F), [QA31A](https://lab.ferramos.com/matrix.html?case=QA31A).

## Clanes · Flujos comprobados

Organizar la participación en equipo y administrar su liderazgo.

**Qué quedó comprobado**

- Crear, buscar y unirse a un clan público funciona desde la pantalla.
- El clan activo se conserva al recargar.
- Se puede compartir una invitación y enviar una solicitud a un clan privado.
- Transferir liderazgo, salir y disolver funcionan con sus confirmaciones.

**Qué falta completar o verificar**

- Agregar la gestión de solicitudes y expulsión de miembros en la pantalla.
- La aceptación de solicitudes quedó comprobada por API.

Pruebas: [CLAN-02](https://lab.ferramos.com/matrix.html?case=CLAN-02), [CLAN-04](https://lab.ferramos.com/matrix.html?case=CLAN-04), [CLAN-05](https://lab.ferramos.com/matrix.html?case=CLAN-05), [CLAN-06](https://lab.ferramos.com/matrix.html?case=CLAN-06), [CLAN-08](https://lab.ferramos.com/matrix.html?case=CLAN-08), [CLAN-09](https://lab.ferramos.com/matrix.html?case=CLAN-09), [CLAN-12](https://lab.ferramos.com/matrix.html?case=CLAN-12), [QA36E](https://lab.ferramos.com/matrix.html?case=QA36E).

## Feed y publicaciones · Flujos comprobados

Compartir actividades con la comunidad.

**Qué quedó comprobado**

- Publicar, editar y eliminar contenido propio funciona desde la pantalla.
- La edición se conserva después de recargar.
- El servicio impide modificar publicaciones ajenas.

**Qué falta completar o verificar**

- No se detectó un fallo en los escenarios comprobados de publicación, edición y eliminación.

Pruebas: [FEED-01](https://lab.ferramos.com/matrix.html?case=FEED-01), [FEED-02](https://lab.ferramos.com/matrix.html?case=FEED-02), [FEED-03](https://lab.ferramos.com/matrix.html?case=FEED-03), [QA09B](https://lab.ferramos.com/matrix.html?case=QA09B), [QA24A](https://lab.ferramos.com/matrix.html?case=QA24A).

## Perfil e insignias · Integración pendiente

Consultar el avance, personalizar el perfil y mostrar logros.

**Qué quedó comprobado**

- El perfil y los clanes del estudiante se pueden consultar.
- La API guarda cambios de biografía y privacidad.
- El servicio distingue puntos acumulados, saldo para canjes e impacto aprobado.

**Qué falta completar o verificar**

- Completar los controles de edición en la pantalla.
- El perfil no muestra las insignias que el catálogo identifica como ganadas.

Pruebas: [QA11A](https://lab.ferramos.com/matrix.html?case=QA11A), [QA11B](https://lab.ferramos.com/matrix.html?case=QA11B), [QA10C](https://lab.ferramos.com/matrix.html?case=QA10C), [QA15](https://lab.ferramos.com/matrix.html?case=QA15).

## Notificaciones · Integración pendiente

Informar al estudiante sobre las decisiones de auditoría.

**Qué quedó comprobado**

- El servicio guarda avisos y permite marcarlos como leídos.
- La aprobación de una acción genera un evento en tiempo real.

**Qué falta completar o verificar**

- La pantalla muestra ejemplos y no consulta los avisos reales.
- Integrar la lista, la lectura y el contador con el servicio.

Pruebas: [QA10B](https://lab.ferramos.com/matrix.html?case=QA10B), [QA21A](https://lab.ferramos.com/matrix.html?case=QA21A), [QA21C](https://lab.ferramos.com/matrix.html?case=QA21C), [QA37A](https://lab.ferramos.com/matrix.html?case=QA37A).

## Tienda y rankings · Flujos comprobados

Canjear recompensas y consultar clasificaciones.

**Qué quedó comprobado**

- El canje confirmado guarda la adquisición y descuenta el saldo disponible.
- El canje conserva los puntos históricos.
- Las clasificaciones de usuarios y clanes están disponibles.

**Qué falta completar o verificar**

- Comprobar todas las variantes de recompensas y su equipamiento visual.

Pruebas: [ROUTE-06-D](https://lab.ferramos.com/matrix.html?case=ROUTE-06-D), [QA08A](https://lab.ferramos.com/matrix.html?case=QA08A), [QA08B](https://lab.ferramos.com/matrix.html?case=QA08B), [GAP-10](https://lab.ferramos.com/matrix.html?case=GAP-10).

## Administración y amistades · Servicio comprobado

Funciones disponibles por API que todavía necesitan completar su interfaz.

**Qué quedó comprobado**

- Se pueden enviar y aceptar solicitudes de amistad por API.
- El administrador puede cambiar roles y consultar su historial.
- Un estudiante no puede cambiar roles; el último administrador está protegido.

**Qué falta completar o verificar**

- Crear los recorridos de amistades y gestión de usuarios.
- Corregir la creación, edición y eliminación de acciones en el catálogo administrativo.

Pruebas: [QA17B](https://lab.ferramos.com/matrix.html?case=QA17B), [QA17D](https://lab.ferramos.com/matrix.html?case=QA17D), [QA29D](https://lab.ferramos.com/matrix.html?case=QA29D), [QA29E](https://lab.ferramos.com/matrix.html?case=QA29E), [QA29F](https://lab.ferramos.com/matrix.html?case=QA29F), [QA29G](https://lab.ferramos.com/matrix.html?case=QA29G), [QA12A](https://lab.ferramos.com/matrix.html?case=QA12A), [QA38A](https://lab.ferramos.com/matrix.html?case=QA38A), [QA38B](https://lab.ferramos.com/matrix.html?case=QA38B).

## Páginas auxiliares · Pantallas comprobadas

Rutas adicionales incluidas en el inventario del frontend.

**Qué quedó comprobado**

- Home y la biblioteca de componentes se muestran en escritorio y móvil.
- Shop lleva a la experiencia de tienda.
- Se comprobó el comportamiento de una dirección inexistente.

**Qué falta completar o verificar**

- Las cifras de la biblioteca de componentes son ejemplos visuales.

Pruebas: [ROUTE-03-D](https://lab.ferramos.com/matrix.html?case=ROUTE-03-D), [ROUTE-04-D](https://lab.ferramos.com/matrix.html?case=ROUTE-04-D), [ROUTE-07-D](https://lab.ferramos.com/matrix.html?case=ROUTE-07-D), [ROUTE-17-D](https://lab.ferramos.com/matrix.html?case=ROUTE-17-D).

## Producto final y despliegue · Sin verificar

Comprobaciones necesarias para llevar esta versión al entorno compartido.

**Qué quedó comprobado**

- La compilación de producción del frontend pasó.
- El backend aprobó 697 pruebas automatizadas.

**Qué falta completar o verificar**

- Verificar despliegue, migraciones y almacenamiento real.
- Probar instalación PWA, QR, otros navegadores y dispositivos físicos.
- Medir rendimiento y revisar accesibilidad completa.

Pruebas: [FE-BUILD](https://lab.ferramos.com/matrix.html?case=FE-BUILD), [BE-SUITE](https://lab.ferramos.com/matrix.html?case=BE-SUITE), [GAP-02](https://lab.ferramos.com/matrix.html?case=GAP-02), [GAP-03](https://lab.ferramos.com/matrix.html?case=GAP-03), [GAP-04](https://lab.ferramos.com/matrix.html?case=GAP-04), [GAP-05](https://lab.ferramos.com/matrix.html?case=GAP-05), [GAP-06](https://lab.ferramos.com/matrix.html?case=GAP-06), [GAP-07](https://lab.ferramos.com/matrix.html?case=GAP-07), [GAP-08](https://lab.ferramos.com/matrix.html?case=GAP-08).

## Fallos confirmados

### El formulario no registra la acción

Al completar el formulario, la pantalla muestra una vista previa, pero no crea un registro en la base de datos.

**Siguiente paso:** Conectar el envío del formulario y mostrar la confirmación del resultado.

[Ver evidencia](https://lab.ferramos.com/matrix.html?case=QA04).

### La bandeja de acciones pendientes no carga

La pantalla recibe un error al consultar las acciones pendientes de revisión.

**Siguiente paso:** Ajustar la consulta al contrato del servicio y comprobar la revisión desde la pantalla.

[Ver evidencia](https://lab.ferramos.com/matrix.html?case=QA06C).

### Los avisos de la pantalla son ejemplos

La pantalla no consulta las notificaciones reales de la cuenta.

**Siguiente paso:** Conectar la lista, la lectura y el contador con los avisos del servicio.

[Ver evidencia](https://lab.ferramos.com/matrix.html?case=QA10B).

### La edición no conserva el cambio

El servicio responde que la operación terminó, pero el valor solicitado no cambia al volver a consultar.

**Siguiente paso:** Corregir el guardado de la edición administrativa.

[Ver evidencia](https://lab.ferramos.com/matrix.html?case=QA12A).

### Las insignias ganadas no aparecen en el perfil

El catálogo reconoce una insignia obtenida, pero el perfil devuelve una lista vacía.

**Siguiente paso:** Unificar los logros del catálogo con la respuesta y la presentación del perfil.

[Ver evidencia](https://lab.ferramos.com/matrix.html?case=QA10C).

### La sesión falla al renovarse por segunda vez

La primera renovación funciona; la segunda falla y elimina la sesión.

**Siguiente paso:** Guardar el token de renovación actualizado y comprobar renovaciones sucesivas.

[Ver evidencia](https://lab.ferramos.com/matrix.html?case=QA16G).

### Crear una acción devuelve un error del servidor

El alta administrativa de una acción falla con una respuesta HTTP 500.

**Siguiente paso:** Completar el alta y sus validaciones con respuestas controladas.

[Ver evidencia](https://lab.ferramos.com/matrix.html?case=QA38A).

### Eliminar una acción referenciada devuelve un error

Eliminar una acción utilizada por otros registros falla con una respuesta HTTP 500.

**Siguiente paso:** Resolver o rechazar la eliminación según sus referencias con un mensaje controlado.

[Ver evidencia](https://lab.ferramos.com/matrix.html?case=QA38B).

## Alcance de la evidencia

El ingreso Microsoft corresponde a una grabación institucional anterior del mismo día; no se repitió en las revisiones actuales. Producción, fotografía real, PWA, QR, otros navegadores, rendimiento y accesibilidad completa siguen pendientes.

[Matriz completa](https://lab.ferramos.com/matrix.html) · [Respuestas de las APIs](https://lab.ferramos.com/api-output.html) · [Video](https://lab.ferramos.com/index.html).