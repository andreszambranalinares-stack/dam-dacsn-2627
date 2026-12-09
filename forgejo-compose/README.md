# Forgejo con Docker Compose

Forja Git [Forgejo](https://forgejo.org) desplegada con Docker Compose.

## Servicios

| Servicio | Imagen |
| --- | --- |
| Forgejo | `codeberg.org/forgejo/forgejo:17` |
| Base de datos | `postgres:18` |
| Caché | `redis:7.2` |
| Correo de pruebas | `axllent/mailpit:v1.32` |

## Uso

```sh
cp .env.ejemplo .env   # rellenar DIRECCION, BD_CONTRASENA y REDIS_CONTRASENA
docker compose up -d
```

Forgejo queda en el puerto 3000 y SSH en el 2222, ambos configurables con `PUERTO` y `PUERTO_SSH`. La interfaz de Mailpit usa el puerto definido en `PUERTO_CORREO`. La instalación inicial queda bloqueada (`INSTALL_LOCK=true`), así que la configuración se hace con las variables de entorno.
