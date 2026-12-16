# 001 · Modelo de datos y API MVP

**Estado:** propuesta

## Qué hace

Define y entrega el núcleo de datos y servicio de Xarxallibres Lite. Proporciona la persistencia compartida en la nube y las operaciones mínimas para que un usuario básico inicie sesión y consulte solo sus libros, y para que la aplicación de escritorio registre libros. Los dos clientes usan el mismo contrato de servicio.

## Por qué

La aplicación móvil y la de escritorio necesitan una fuente de datos común. Acordar primero el modelo y el contrato reduce inconsistencias, permite desarrollar los clientes en paralelo y evita que una cuenta pueda consultar datos de otra.

## Requisitos y criterios de aceptación

- [ ] El grupo acuerda con el profesorado el stack, proveedor cloud, modelo de libro/curso/usuario, relación libro-usuario, contrato de API y control de acceso de escritura; las decisiones quedan documentadas antes de implementar.
- [ ] La base de datos conserva usuarios y libros y la relación definida entre ellos; las restricciones impiden relaciones inválidas y duplicados según las reglas aprobadas.
- [ ] `POST /api/v1/auth/login` acepta credenciales válidas y devuelve una sesión/token utilizable por el cliente; credenciales inválidas producen un error de autenticación sin revelar si una cuenta concreta existe.
- [ ] `GET /api/v1/me/books` exige una sesión válida y devuelve exclusivamente los libros vinculados al usuario autenticado; no permite cambiar de usuario enviando un identificador en la petición.
- [ ] `POST /api/v1/books` valida los campos acordados y persiste un libro; el mecanismo acordado restringe la escritura administrativa sin añadir un login interactivo a la aplicación de escritorio.
- [ ] El API rechaza entradas inválidas con errores documentados y códigos HTTP coherentes, y los clientes pueden distinguir fallos de validación, autenticación y servicio.
- [ ] Las pruebas cubren login válido e inválido, consulta sin sesión, aislamiento entre dos usuarios, alta válida e inválida, y persistencia de la relación libro-usuario.
- [ ] La configuración de desarrollo y despliegue no incluye secretos versionados; hay instrucciones reproducibles para ejecutar pruebas y desplegar el servicio y la base de datos.

## Fuera de alcance

- Gestión completa de cuentas, recuperación de contraseñas y administración de cursos.
- Listado global de usuarios/libros, búsquedas avanzadas, filtros y operaciones de edición/borrado.
- Una solución de administración abierta a Internet sin autenticación o restricción de acceso. La forma de permitir altas sin login en el cliente debe resolverse y validarse antes de publicar escrituras.
