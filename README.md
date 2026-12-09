# DACSN 2026-2027

Prácticas del módulo Despliegue de Aplicaciones en Contenedores y Servicios en la Nube (DACSN), 2º DAM.

- Alumno: Andrés Zambrana Linares
- Servidor de trabajo: `dockerhost`

## Prácticas

| Carpeta | Contenido | Estado |
|---|---|---|
| [`actividad-3-3-tienda`](actividad-3-3-tienda) | Tienda PrestaShop 8.2 con MariaDB y correo en Docker Compose. | En curso |
| [`youurls-acortador`](youurls-acortador) | Acortador de URLs YOURLS detrás de nginx, con MariaDB. | Terminada |
| [`forgejo-compose`](forgejo-compose) | Forja Forgejo con PostgreSQL, Redis y Mailpit. | Terminada |
| [`app-ref-gestor-tareas`](app-ref-gestor-tareas) | Aplicación de referencia del módulo (API Spring Boot y frontend con Vite) sobre la que se practica el despliegue. | Material del módulo |

## Cómo desplegar una práctica

Cada carpeta con un `compose.yaml` lleva un `.env.ejemplo` con las variables que necesita. Se copia a `.env`, se rellenan los valores y se levanta con:

```
docker compose up -d
```

Los ficheros `.env`, `*.key` y `*.pem` están excluidos del repositorio.

## Historial

Antes de unificarse aquí, las prácticas vivían en repositorios separados: `DACSN-Actividad3.3`, `DACSN-YouURLS`, `DACSN-2026-FORGEJO` y `app-ref-gestor-tareas` (fork del repositorio del profesor). Siguen disponibles, archivados, con su historial de commits.
