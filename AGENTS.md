# AGENTS.md

## Contexto del proyecto
API PHP académica con enrutador propio y recursos de empleados, departamentos y skills.

## Estructura
index.php, lib/Router.php, controllers/, models/, views/, public/.

## Entorno
PHP con Apache y reescritura de rutas; prefijo /accesodatos. Consultar los modelos antes de modificar persistencia.

## Comprobaciones
php -l en archivos PHP; probar manualmente los métodos HTTP documentados con datos de prueba.

## Normas para cambios
- Leer el README y revisar el estado de Git antes de editar.
- Trabajar con cambios pequeños, específicos y reversibles.
- Conservar los archivos académicos y no cambiar visibilidad, licencias ni ramas principales sin autorización.
- No incluir credenciales, datos personales ni archivos locales de configuración en commits o registros.
- No actualizar dependencias mayores ni alterar datos existentes sin evaluar compatibilidad.
- No afirmar que las pruebas han pasado si no se han ejecutado. Documentar fallos y pasos pendientes.

## Continuidad entre sesiones
Al terminar una sesión de mantenimiento, actualizar un resumen breve en este archivo con fecha, cambios, versiones comprobadas, pruebas realmente ejecutadas, errores, copia o rama de seguridad y siguiente tarea. No guardar chats completos ni secretos.

### Estado inicial
- 2026-11-28: documentación de mantenimiento creada; ejecución de pruebas funcionales pendiente de verificar.
