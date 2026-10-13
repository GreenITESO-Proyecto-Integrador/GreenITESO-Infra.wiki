# Datos demo para desarrollo local

Actualizado el **2026-10-13**. El [PR Backend #33](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/pull/33) ya está fusionado en `dev`. Para desarrollar o probar con escenarios de ejemplo, crea los datos en tu PostgreSQL local; no necesitas una cuenta ni credenciales de Neon.

## Arranque desde un clon nuevo

Necesitas Git, Docker con Compose y `make`. En una terminal:

```sh
git clone -b dev https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend.git
cd GreenITESO-Backend
make init-local
make compose-up
```

Deja esa terminal abierta. En otra terminal, dentro de `GreenITESO-Backend`:

```sh
make migrate
docker compose exec -T app python app/manage.py bootstrap_dev
make db-smoke
```

Si tu equipo tiene el ejecutable separado, cambia `docker compose` por `docker-compose` en el comando de `bootstrap_dev`. Los targets `make` detectan ambos. Si ya estás en tu rama `dev`, ejecuta `git pull --ff-only origin dev` antes de arrancar; conserva tu `.env` local.

`bootstrap_dev` carga el catálogo provisional y crea 20 usuarios sintéticos, clanes, campañas, misiones y 24 registros de acciones. En una base nueva, una segunda ejecución no duplica esas filas. `make db-smoke` debe mostrar `DB_SMOKE OK` y conteos de `User` y `ActionLog` de al menos 20 y 24, respectivamente. El catálogo y sus puntos son **DRAFT**; no son valores aprobados por Producto. La fixture local difiere de la sintética usada en Neon `dev`, así que estos son escenarios comparables, no una copia exacta de la base compartida.

Los usuarios `demo-...@example.invalid` sirven para consultar relaciones y estados, pero no tienen contraseña ni identidad Microsoft Entra para iniciar sesión. Para probar login local usa el [modo mock local](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/blob/dev/docs/auth-microsoft-entra.md). Para detalles, casos de error y un reset aislado, consulta la [guía de semillas de Backend](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/blob/dev/docs/semillas-locales.md).

Cuando termines, `make compose-down` detiene los contenedores y conserva el volumen PostgreSQL local. [Docker documenta la persistencia de los volúmenes nombrados](https://docs.docker.com/reference/cli/docker/compose/down/).
