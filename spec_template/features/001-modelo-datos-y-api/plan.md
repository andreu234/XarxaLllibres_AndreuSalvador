# 001 · Modelo de datos y API MVP — Plan

## Enfoque

Primero cerrar las decisiones de dominio, stack y seguridad con el grupo y el profesorado. Después construir una API única sobre una base de datos relacional, con autenticación para el usuario móvil y autorización de escritura administrativa diseñada para el despliegue real. Mantener el contrato independiente de los detalles de interfaz para que ambos clientes puedan integrarse contra él.

## Implementación

1. Registrar el stack acordado, versiones, proveedor cloud, responsables y restricciones de despliegue; aprobar el modelo conceptual y el flujo de asociación entre libro y usuario.
2. Especificar entidades, restricciones y migraciones para usuarios, libros y, si se acuerda, cursos; usar datos ficticios en las pruebas.
3. Implementar login seguro y gestión/validación de la sesión en el servicio, sin exponer contraseñas ni datos sensibles.
4. Implementar consulta de libros del usuario autenticado, obteniendo su identidad de la sesión validada y no de un parámetro controlado por el cliente.
5. Implementar alta de libros con validación en servidor. Aplicar el control de acceso administrativo acordado sin requerir login interactivo de escritorio y sin incluir secretos compartidos en la aplicación.
6. Documentar el contrato HTTP/JSON y los errores; probar los casos funcionales, de aislamiento, validación y autorización.
7. Configurar y desplegar API y base de datos en cloud con secretos fuera del repositorio; verificar el flujo contra el entorno desplegado y documentar configuración, operación y limitaciones.

## Decisiones que debe cerrar el equipo

- Framework/lenguaje de backend, clientes móvil/escritorio, proveedor cloud, base de datos y versiones.
- Campos obligatorios y opcionales del libro; ISBN único o no, cursos normalizados o texto, y reglas para datos incompletos.
- Si un libro puede pertenecer a uno o varios usuarios y cómo se crea esa relación desde el flujo administrativo.
- Cómo restringir de forma segura `POST /api/v1/books` sin login interactivo en escritorio. No considerar una clave embebida en el cliente un control suficiente para un servicio público.
- Formato y duración de sesión/token, y cómo se almacenan de forma segura las credenciales.

## Riesgos

- **Altas administrativas expuestas sin autenticación** — no desplegar la escritura públicamente hasta implementar y probar el mecanismo de restricción elegido.
- **Filtración de libros entre usuarios** — derivar la identidad de la sesión en el servidor y probar explícitamente con cuentas distintas.
- **Stack o esquema acordado demasiado tarde** — resolverlos en el arranque y validar el diseño antes de empezar a desarrollar clientes.
- **Datos personales o secretos en pruebas/prompts** — utilizar datos ficticios, configuración local ignorada por Git y secretos del proveedor cloud.
