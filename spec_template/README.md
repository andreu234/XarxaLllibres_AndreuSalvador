# Xarxallibres Lite — especificaciones del proyecto

Esta carpeta contiene la constitución y las especificaciones vivas de Xarxallibres Lite. Se trabaja con desarrollo dirigido por especificaciones (SDD): primero se acuerda qué se va a construir, después se planifica, se divide en tareas, se implementa y se verifica. La especificación es la referencia compartida por el equipo y por las herramientas de IA; no sustituye la revisión del código ni la validación del profesorado.

## Estructura

```text
spec_template/
├── constitution/
│   ├── mission.md       # propósito, usuarios y límites
│   ├── tech-stack.md    # arquitectura, decisiones técnicas y reglas
│   └── roadmap.md       # fases y estado
└── features/
    └── 001-modelo-datos-y-api/
        ├── spec.md      # alcance y criterios comprobables
        ├── plan.md      # enfoque técnico
        └── tasks.md     # trabajo pendiente y verificaciones
```

## Cómo trabajar con estas especificaciones

1. El grupo acuerda roles, tecnologías, calendario y herramientas colaborativas; registra las decisiones y responsables en el acta del grupo.
2. Presenta el diseño y los prototipos al profesorado para su validación antes de desarrollar.
3. Para cada fase, revisa la constitución y completa `spec.md` con requisitos y criterios de aceptación medibles.
4. Completa `plan.md` con archivos, arquitectura, riesgos y decisiones; después divide el trabajo en `tasks.md`.
5. Implementa en incrementos pequeños. Actualiza la especificación si cambia un requisito, y comunica el cambio al equipo.
6. Ejecuta las pruebas adecuadas, revisa manualmente el resultado y comprueba que no se han incluido secretos ni datos reales.
7. Actualiza el roadmap al completar y validar los criterios de aceptación.

## Uso responsable de herramientas de IA

La IA es una herramienta de apoyo: el equipo dirige el trabajo, comprende los cambios y conserva la responsabilidad sobre las decisiones. Al pedir ayuda, proporciona rol, contexto, tarea concreta, restricciones y formato esperado. No compartas contraseñas, claves, datos personales ni información real de usuarios. Verifica las respuestas con documentación oficial de las versiones usadas, pruebas y revisión humana; no des por correcto un resultado solo porque compile.

Estas prácticas siguen el enfoque SDD, el bucle de verificación y las recomendaciones de seguridad y supervisión de [Curso IA — davangu.github.io](https://davangu.github.io/Curso-IA/#fuentes). Para registrar acuerdos de equipo, se recomienda usar un repositorio Git compartido, tablero de tareas y documentación de diseño/prototipos.

## Estado de las decisiones

El repositorio no incluye todavía una aplicación ni manifiestos que determinen el stack. Las tecnologías propuestas en `constitution/tech-stack.md` son opciones para que el grupo las evalúe y acuerde; no deben tratarse como decisiones aprobadas hasta registrarlas en el acta y validarlas con el profesorado.
