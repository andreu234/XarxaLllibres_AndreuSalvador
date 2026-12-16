# 001 · Modelo de datos y API MVP — Tareas

- [ ] Crear el acta de arranque: roles, responsables, calendario, repositorio, tablero y mecanismos de colaboración.
- [ ] Comparar y acordar tecnologías y proveedor cloud; registrar versiones, coste, criterios de elección y documentación oficial.
- [ ] Diseñar el modelo de usuario, libro, curso (si aplica) y relación libro-usuario; acordar ISBN, campos obligatorios y reglas de duplicados.
- [ ] Diseñar y validar con el profesorado el flujo de administración sin login y el control de acceso del endpoint de alta.
- [ ] Prototipar los flujos principales y acordar contrato API, formato de sesión y errores.
- [ ] Implementar esquema/migraciones y datos ficticios de prueba.
- [ ] Implementar autenticación y consulta autenticada de libros propios.
- [ ] Implementar alta de libros con validación y autorización administrativa acordada.
- [ ] Añadir pruebas de autenticación, aislamiento entre usuarios, validación, autorización y persistencia.
- [ ] Documentar configuración local, variables requeridas, pruebas, despliegue cloud y contrato API sin incluir valores secretos.
- [ ] Ejecutar pruebas de aceptación contra los criterios de `spec.md`, revisar cambios con el equipo y obtener validación docente.
- [ ] Mover la fase a «Hecho» en `../../constitution/roadmap.md` solo cuando esté verificada.

## Mantenimiento

- [ ] Actualizar la especificación y el contrato API junto con cualquier cambio incompatible.
- [ ] Revisar permisos, configuración de secretos, dependencias y pruebas antes de cada despliegue.
