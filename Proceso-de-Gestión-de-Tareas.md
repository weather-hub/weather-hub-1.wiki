# Proceso de Gestión de Tareas

## 1. Introducción

Este documento define el proceso formal para la gestión de tareas en el repositorio weather-hub-1. El objetivo es estandarizar el flujo de trabajo, asegurar la trazabilidad de los cambios y mantener la calidad del código mediante el uso de Integración Continua (CI) y políticas de ramas automatizadas.

## 2. Definición de Tareas

Todos los elementos de trabajo se gestionarán a través de las Issues de GitHub. A continuación se define su taxonomía.

### 2.1. Templates

Se utilizarán las Templates configuradas en el repositorio para categorizar las tareas según su naturaleza:

- **Bug Report**: Para reportar errores o comportamientos inesperados.
- **Feature Request**: Para nuevas funcionalidades, mejoras del sistema o documentación.

### 2.2. Issue Type

Las categorías de tipo definidas son:

- **Bug**: Problema o comportamiento inesperado.
- **Feature**: Solicitud, idea o nueva funcionalidad.
- **Task**: Una tarea específica de mantenimiento o gestión.

### 2.3. Labels

Se utilizarán Labels para indicar diferentes aspectos de las tareas y facilitar su filtrado:

- `documentation`: Documentación del proyecto.
- `fix`: Correcciones de código.
- `hard`: Tarea de alta complejidad.
- `incidence`: Incidencia crítica.
- `low`: Prioridad baja.
- `mandatory`: Tarea obligatoria.
- `medium`: Prioridad media.
- `planned`: Tarea planificada.
- `PR by mistake`: Pull Request creado por error.
- `test`: Relacionado con pruebas y testing.
- `unplanned`: Tarea no planificada.

### 2.4. Estados del Ciclo de Vida

Las tareas pasarán por los siguientes estados, reflejados en las columnas del GitHub Project:

- **Todo**: Tareas creadas y pendientes de comenzar.
- **In Progress**: Tareas que se están desarrollando activamente.
- **Done**: Tareas completadas, mergeadas en trunk y desplegadas.

### 2.5. Roles

- **Autor**: Quien crea la issue (puede ser cualquier miembro del equipo).
- **Asignado (Assignee)**: Responsable de ejecutar la tarea técnica.

## 3. Flujo de Trabajo (Workflow)

El equipo seguirá el siguiente procedimiento secuencial para abordar cualquier tarea.

### Paso 1: Creación de la Tarea

Toda unidad de trabajo debe nacer como una Issue en GitHub.

1. Navegar a la pestaña **Issues** > **New Issue**.
2. Seleccionar la Template adecuada (Planned Work, Unplanned Work o Test WI).
3. Cumplimentar la descripción detallada.
4. Asignar las etiquetas (Label) correspondientes según su naturaleza y prioridad.

### Paso 2: Selección y Branching

Cuando un desarrollador esté listo para comenzar una tarea:

1. Asignarse la Issue a sí mismo en GitHub ("Assignees") si no se asignó durante la creación.
2. Mover la tarjeta del estado **Todo** a **In Progress** en el Project Board.
3. Crear una rama en el repositorio remoto a partir de la rama trunk. **Las ramas solo pueden ser de dos tipos:**
   - `feature/nombre-descriptivo-tarea`: Para nuevas funcionalidades.
   - `task/nombre-descriptivo-tarea`: Para tareas de mantenimiento o mejoras.

### Paso 3: Desarrollo Local

1. Hacer checkout de la rama creada en el entorno local.
2. Realizar el trabajo técnico necesario.
3. **Pre-commit**: Antes de cada commit, es obligatorio ejecutar los hooks de pre-commit para asegurar que el código pasa los linters y tests básicos, garantizando el flujo correcto de CI:
```bash
pre-commit run --all-files
```
4. **Commits**:
   - Deben seguir la especificación Conventional Commits (ej: `feat: añadir login`, `fix: corregir error de cálculo`, etc.).

### Paso 4: Push al Repositorio Remoto

Una vez finalizado el desarrollo en local y realizados los commits:

1. Hacer push de tu rama al repositorio remoto:

```bash
git push origin feature/nombre-descriptivo-tarea
```

o

```bash
git push origin task/nombre-descriptivo-tarea
```

2. Este push **dispara automáticamente los GitHub Actions** asociados a la rama.

### Paso 5: Validación de Políticas de Rama y Revisión

Una vez que se ha hecho push, se ejecutan automáticamente:

- **GitHub Actions**: Ejecutan los tests, validaciones de código y cualquier otra verificación configurada.
- **Política de Ramas**: Valida que se cumplan los requisitos de calidad.

**Importante**: No puedes mergear a trunk o main hasta que todos los checks de la política de ramas hayan pasado exitosamente (actions).

### Paso 6: Merge a Trunk

Una vez que todos los checks han pasado:

1. Mergear la rama a `trunk`.
2. Confirmar que el merge se ha completado exitosamente.

### Paso 7: Integración Continua y Versionado

Una vez mergeado en trunk:

1. El nuevo push a `trunk` **dispara automáticamente los GitHub Actions nuevamente**.
2. Si todos los checks pasan, se ejecutan automáticamente:
   - **Creación de una nueva etiqueta (tag)** en el repositorio con el nuevo número de versión.
   - **Actualización de la versión** del proyecto según la estrategia de versionado configurada.

### Paso 8: Despliegue Automático

Una vez que la política de ramas valida que todos los checks pasaron correctamente:

1. **Render detecta el nuevo tag** y el cambio de versión en el repositorio.
2. **Render inicia automáticamente el despliegue** de la nueva versión en el entorno de producción.
3. La nueva funcionalidad o corrección está disponible en el servidor.

### Paso 9: Finalización

Una vez completado el despliegue:

1. Mover la Issue a la columna **Done** en el Project.
2. Cerrar la Issue.
3. Borrar la rama de trabajo (`feature/...` o `task/...`) tanto local como remotamente para mantener limpio el repositorio:

```bash
git branch -d nombre-rama
git push origin --delete nombre-rama
```

## 4. Resumen de la Automatización

El flujo está completamente automatizado para garantizar calidad y trazabilidad:

| Evento | Acción Automática |
|--------|------------------|
| Push a rama de feature/task | Ejecutan GitHub Actions (tests, linters, etc.) |
| Merge a trunk | Validación de política de ramas |
| Push a trunk | Creación de tag y actualización de versión |
| Check pass de política de ramas | Render inicia despliegue automático |

Esta forma de trabajo asegura que **solo código de calidad llegue a producción** y que **todo cambio sea totalmente trazable y automatizado**.