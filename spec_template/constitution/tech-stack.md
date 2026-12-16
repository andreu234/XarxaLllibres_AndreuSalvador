# Arquitectura, tecnologías y convenciones

## Estado de las decisiones

El repositorio todavía no contiene código ni manifiestos que revelen tecnologías escogidas. Las opciones de esta sección son una propuesta inicial, no una selección hecha por el grupo. Antes de implementar, el equipo debe elegir y registrar lenguaje, frameworks, proveedor cloud, herramientas y versiones en el acta; el profesorado debe validar el diseño.

## Arquitectura objetivo

- **Clientes:** aplicación móvil para usuario básico y aplicación de escritorio para administración.
- **Servicio:** API REST sobre HTTPS con respuestas JSON, compartida por ambos clientes.
- **Persistencia:** base de datos relacional alojada en la nube, adecuada para usuarios, libros, cursos y sus relaciones.
- **Despliegue:** API y base de datos en un proveedor cloud elegido por el equipo; desarrollo local y producción deben usar configuraciones separadas.
- **Propuesta de stack para evaluar:** backend Java con Spring Boot, PostgreSQL, Android con Kotlin y Jetpack Compose, y escritorio JavaFX. Comparar esta opción con los conocimientos del grupo, los requisitos del ciclo, coste, alojamiento y validación docente antes de adoptarla.

## Tecnologías acordadas por el grupo

Completar después de la decisión y mantener actualizado:

- **Backend/API:** pendiente.
- **Base de datos y proveedor cloud:** pendiente.
- **Aplicación móvil:** pendiente.
- **Aplicación de escritorio:** pendiente.
- **Pruebas, integración y despliegue:** pendiente.
- **Versiones y enlaces a documentación oficial:** pendientes.

## Contrato de API inicial

Usar HTTPS fuera del entorno local y prefijo versionado `/api/v1` (o documentar la alternativa acordada). El contrato formal se concretará en la especificación de cada feature.

- Login de usuario básico frente a las cuentas de la base de datos: `POST /api/v1/auth/login`.
- Consultar los libros asociados al usuario autenticado: `GET /api/v1/me/books`.
- Registrar un libro desde la aplicación administrativa: `POST /api/v1/books`.
- Responder con códigos HTTP coherentes y errores JSON documentados; validar cada entrada en el servicio, sin confiar en la validación del cliente.
- La autenticación y autorización se aplican en el servicio. Nunca aceptar del móvil un identificador de usuario como prueba de identidad; derivar el usuario de la sesión/token validado.
- La autorización del alta administrativa sin login sigue pendiente de decisión de seguridad y despliegue. No exponer un endpoint de escritura públicamente sin acordar cómo se restringe y protegería.

## Modelo de dominio mínimo propuesto

Validar nombres y campos con el equipo y el profesorado antes de cerrar el esquema:

- **Usuario:** identificador, nombre de usuario o correo único y credencial almacenada de forma segura mediante hash; nunca guardar contraseñas en texto claro.
- **Libro:** identificador, ISBN (si se dispone de él), título y datos de asignatura/curso acordados.
- **Curso:** identificador y nombre, si el grupo decide normalizar cursos como entidad.
- **Relación usuario-libro:** necesaria para que «mis libros» sea una consulta inequívoca. Acordar si cada libro pertenece a un único usuario o puede vincularse a varios, y cómo se crea esa relación al registrar un libro.

Definir restricciones de unicidad, campos obligatorios, relaciones, borrado y datos de prueba en el esquema acordado. No inferir propiedad de un libro solo a partir de datos enviados por el cliente.

## Organización y convenciones

- Separar responsabilidades por capas/módulos y mantener el contrato de API documentado para los dos clientes.
- Usar nombres coherentes con el lenguaje elegido; documentar el idioma de nombres de código y mensajes cuando se cierre el stack.
- Validar entradas en límites de confianza y devolver errores explícitos y comprensibles; evitar fallos silenciosos.
- Mantener pruebas unitarias para reglas de dominio, pruebas de integración para persistencia/API y pruebas de aceptación para los flujos móvil-escritorio-servicio.
- No guardar secretos en Git. Usar variables de entorno/configuración local ignorada por Git y configuración segura del proveedor cloud.
- No introducir librerías, servicios de pago ni complejidad que no justifique un requisito aprobado.

## Interfaz y accesibilidad

- Móvil: pantalla de login y pantalla principal que muestre los libros del usuario; contemplar carga, lista vacía, errores recuperables y salida/cierre de sesión.
- Escritorio: formulario de alta con campos etiquetados, validación, confirmación de éxito y mensajes de error.
- Crear prototipos antes del desarrollo y validar navegación, campos y estados con el equipo/profesorado.
- Mantener textos claros, navegación consistente y controles accesibles; acordar sistema visual y localización en el diseño.

## Límites de seguridad y datos

- No incluir credenciales, claves API, tokens, datos personales reales ni copias de bases de datos reales en el repositorio, prompts o ejemplos.
- Usar cuentas y libros ficticios en desarrollo, documentación, capturas y pruebas.
- Aplicar mínimo privilegio a las credenciales de base de datos y separar los permisos de lectura y escritura cuando el proveedor lo permita.
- El login móvil no debe exponer contraseñas ni devolver información de otros usuarios.
- Evaluar y documentar el riesgo de que la aplicación de escritorio no requiera login; limitar el acceso de escritura antes de exponer el servicio a Internet.

## Comandos

Pendientes hasta elegir tecnologías. Al decidirlas, añadir comandos reproducibles para ejecutar cada cliente/servicio, pruebas, lint/format, build y despliegue; documentar requisitos de instalación y no inventar comandos que el proyecto no soporte.
