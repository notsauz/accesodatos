# Acceso a datos | API PHP

[![Comprobaciones automáticas](https://github.com/notsauz/accesodatos/actions/workflows/checks.yml/badge.svg?branch=main)](https://github.com/notsauz/accesodatos/actions/workflows/checks.yml)

Proyecto académico de desarrollo de una API para gestionar empleados, departamentos y competencias (skills), con una arquitectura organizada en modelos, vistas y controladores.

## Tecnologías

PHP, HTTP, JSON, Apache y enrutamiento propio.

## Estructura

- `index.php`: punto de entrada y definición de rutas.
- `lib/Router.php`: enrutador.
- `controllers/`: controladores HTTP.
- `models/`: modelos de empleados, departamentos y skills.
- `views/` y `public/`: presentación y recursos.

## Ejecución local

Clona el repositorio en el directorio web de Apache (por ejemplo, `htdocs/accesodatos` en XAMPP). Habilita la reescritura de URLs y la configuración de `.htaccess`. Revisa los modelos y su configuración de datos antes de arrancar. El prefijo de las rutas es `/accesodatos`.

## API

| Método | Ruta relativa | Operación |
| --- | --- | --- |
| GET | /api/empleados | Consulta de empleados |
| GET | /api/departamentos | Listar departamentos |
| GET | /api/departamentos/{id} | Consultar departamento |
| POST | /api/departamentos | Crear departamento |
| PUT | /api/departamentos/{id} | Actualizar departamento |
| DELETE | /api/departamentos/{id} | Eliminar departamento |
| GET | /api/skills | Listar skills |
| GET | /api/skills/{id} | Consultar skill |
| POST | /api/skills | Crear skill |
| PUT | /api/skills/{id} | Actualizar skill |
| DELETE | /api/skills/{id} | Eliminar skill |

## Ejemplos

```bash
curl http://localhost/accesodatos/api/departamentos
curl -X POST http://localhost/accesodatos/api/departamentos -H "Content-Type: application/json" -d '{"departamento":"Recursos Humanos"}'
curl -X PUT http://localhost/accesodatos/api/departamentos/1 -H "Content-Type: application/json" -d '{"departamento":"Marketing"}'
curl -X DELETE http://localhost/accesodatos/api/departamentos/1
curl http://localhost/accesodatos/api/skills
curl -X POST http://localhost/accesodatos/api/skills -H "Content-Type: application/json" -d '{"nombre":"PHP"}'
curl -X PUT http://localhost/accesodatos/api/skills/1 -H "Content-Type: application/json" -d '{"nombre":"JavaScript"}'
curl -X DELETE http://localhost/accesodatos/api/skills/1
```

Proyecto de aprendizaje; comprobar autenticación, validaciones y configuración antes de publicar un servicio real.

**Autor:** [notsauz](https://github.com/notsauz).
