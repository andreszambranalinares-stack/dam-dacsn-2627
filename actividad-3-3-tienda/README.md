# Actividad 3.3: tienda PrestaShop

Despliegue de una tienda PrestaShop 8.2 con Docker Compose, junto a una base de datos MariaDB 11.8 y un servicio de correo.

Estado: borrador. El `compose.yaml` de `Tienda/` define la base de datos y deja sin completar el servicio de la tienda (variables de entorno, volúmenes y redes).

## Configuración

Copia `.env.ejemplo` a `.env` y rellena los valores. `BD_CONTRASENA` es obligatoria. El fichero `.env` está excluido del repositorio.
