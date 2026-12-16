# Misión

## Qué construimos

Xarxallibres Lite es un sistema en la nube para gestionar libros de texto, con un servicio común que conecta una aplicación móvil para usuarios básicos y una aplicación de escritorio para administración. El MVP permite iniciar sesión desde el móvil, consultar los libros asociados al usuario y registrar libros desde el escritorio.

1. **Servicio y datos en la nube** — API compartida y persistencia centralizada.
2. **Aplicación móvil** — autenticación y consulta de los libros propios.
3. **Aplicación de escritorio** — alta administrativa de libros sin inicio de sesión.

## Para quién

- **Usuario básico:** se autentica desde el móvil y consulta los libros que tiene asociados.
- **Administrador:** registra libros desde la aplicación de escritorio; en el alcance inicial, esta aplicación no requiere login.
- **Equipo de desarrollo y profesorado:** diseñan, revisan y validan la solución como proyecto intermodular.

## Principios

- **Una fuente de datos, varios clientes** — móvil y escritorio consumen el mismo servicio; las reglas de negocio y validaciones no se duplican entre clientes.
- **Privacidad y seguridad desde el diseño** — cada usuario solo accede a sus libros; las credenciales se protegen y los secretos de despliegue no se guardan en el repositorio.
- **Primero un MVP comprobable** — priorizar autenticación, lectura de libros propios y alta de libros antes de filtros o funciones opcionales.
- **Diseño validado antes de implementar** — acordar el modelo de datos, el contrato de la API, los prototipos y las tecnologías con el equipo y el profesorado.
- **IA con supervisión humana** — usar especificaciones, pruebas y documentación oficial; entender y revisar todo cambio asistido por IA.

## Qué NO es

- No es un marketplace, una pasarela de pago ni una red social.
- El MVP no contempla que los usuarios básicos administren libros, usuarios o cursos.
- La aplicación de escritorio no tendrá autenticación en la primera versión; su acceso administrativo deberá limitarse operacionalmente al entorno acordado y revisarse como riesgo antes de publicar el servicio.
- No se asume que el alta de un libro equivalga a asignarlo automáticamente a un usuario: esa relación y el flujo de asignación deben acordarse antes de implementarlos.
- Las funciones opcionales (búsquedas, filtros avanzados, listados globales y gestión de cursos) no bloquean la entrega del MVP.
