# GreenITESO Infra

Estado operativo revisado el 2026-09-14. Para programar con la base de datos,
empieza por el [recorrido local de Backend](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/blob/dev/docs/database-walkthrough.md):
PostgreSQL 18 en Docker, sin cuenta ni credenciales Neon.

- [Ambientes Neon y estado de integración — T3](Neon-ambientes)
- [Inventario Neon y CLI — T1](Neon-inventario)
- [Flujo de migraciones entre equipos — T10](Flujo-de-migraciones)
- [Cuotas y presupuesto — T6; mediciones pendientes](Neon-cuotas)
- [Recuperación — T8; ensayo histórico pendiente](Recuperacion-Neon)

Neon tiene dev/staging/production. Git usa dev/preprod/prod; no confundir ramas
Git, GitHub Environments y ramas Neon. El CD sigue pendiente y no se habilitó
para el video. Suplente, aceptación cloud/production, recuperación y mediciones
conservan pendientes explícitos en sus tickets.
