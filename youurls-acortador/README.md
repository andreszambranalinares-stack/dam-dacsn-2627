# Acortador de URLs con YOURLS

[YOURLS](https://yourls.org) detrás de nginx, con MariaDB 11.8. Los ficheros están en `acortador/`.

## Servicios

| Servicio | Imagen |
| --- | --- |
| `web` | `nginx:1.30`, con la configuración de `nginx/default.conf`. |
| `yourls` | `yourls:1.10.6-fpm` |
| `bd` | `mariadb:11.8`, con comprobación de estado. |

## Uso

Crea un fichero `.env` junto al `compose.yaml` con `DIRECCION`, `ADMIN_PASSWORD` y `BD_PASSWORD`, que son obligatorias. `ADMIN_USUARIO`, `BD_NOMBRE`, `BD_USUARIO` y `PUERTO` tienen valor por defecto (el puerto es el 8080).

```sh
cd acortador
docker compose up -d
```
