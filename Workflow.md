# Proceso de contribución

## Planificación

Las tareas o correcciones a realizar deben definirse como issues e incluirse en el proyecto y tablero correspondiente.

Tareas, tableros y organización:
[click here](https://github.com/orgs/P2JN/projects/1/views/1)

### Crear un issue

Para crear un issue pulse [aquí](https://github.com/P2JN/doit/issues/new/choose)

Se deben seguir una de las plantillas predefinidas:

- Backlog: Plantilla de backlog de tareas
- Bug report: Reporte de un error en una funcionalidad
- Change request: Petición de cambio de una funcionalidad existente
- Planning: Planificación de la iteración
- Retro: Retrospectiva de la iteración
- Review: Review de la iteración
- Story: Historias de usuario de desarrollo
- Task: Tarea técnica concreta (no tiene por qué estar relacionada con un objetivo)

### Tableros

Se hace uso del [nuevo sistema de gestión de projectos de github](https://github.com/P2JN/doit/projects/1). Esto facilita la organización por hitos, la búsqueda, el filtrado y la gestión de tareas, así como, definición de campos numéricos o fechas que facilitan la estimación de tareas y la [visualización en gráficos](https://github.com/orgs/P2JN/projects/1/insights) de ciertas métricas de progreso.

Se usan tableros (tanto listados como kanban) para la gestión de los sprints e iteraciones.

Las principales columnas de los tableros kanban son:

- **Conception**: Tareas sin milestone, no asignadas, sin definición, por refinar ...
- **ToDo**: Tareas asignadas a la milestone en curso y normalmente a un desarrolador
- **InProgress**: Tareas en progreso de ser finalizadas por un desarrollador
- **Review**: Tareas finalizadas esperando a ser validadas por otro desarrollador mediante peer review (deben incluir un comentario con una guía para testear y los criterios de aceptación)
- **Done**: Tareas finalizadas, revisidas y mergueadas a develop.

## Trabajando con issues

### creación

- En conjunto: se crean tareas generales y se dividen responsabilidades
- Jefes de equipo: pueden dividir y restructurar sus tareas

> nota: siempre se deben usar una plantilla de issue para mantener coherencia y consistencia entre tareas

### resolución

- Las tareas se mueven de columna en los tableros según el estado en el que se encuentran
- Una vez terminadas se mantienen en review donde los jefes de equipo deberan asegurar que se cumplen los criterios de aceptación

## Política de ramificación, (gitflow)

![gitflow](https://wac-cdn.atlassian.com/dam/jcr:cc0b526e-adb7-4d45-874e-9bcea9898b4a/04%20Hotfix%20branches.svg?cdnVersion=62)

## Commits

Se debe seguir la siguiente plantilla de commit:

```md
#task - <type>: <description>

[optional body]

[optional footer(s)]
```

> nota: puede solicitarse la instalación de un cli hook que facilita la construcción del mensaje de commit

### tipos de commit

- **fix**: arregla un bug en el código
- **feat**: introduce una nueva funcionalidad
- **wip**: introduce trabajo en progreso que forma parte de un fix o feat mayor, 
- **test**: introduce tests en el código
- **ci** / **config**: introduce configuración y gestión de la integración y/o despliegue
- **style**: introduce estilos y/o mejoras visuales en el código
- **refactor**: refactoriza cierta funcionalidad existente

## Revisión

### Pull Requests

Deben seguir la siguiente plantilla:

```md
closes #task

## cambios

- a
- b
- c

## test / pasos para testear

- a
- b
- c
```

### Revisión de código, (peer review)

- seguir los pasos de revisión de la PR
- iniciar review de github
- revisar el código implementado
  - añadir comentarios en el código si procede
- revisar el funcionamiento o corrección añadidas
- revisar los checks de control de integración
- añadir un comentario de revisión

```md
## review

- a es correcto
- b presenta errores
```

## Integración

El proceso de desarrollo está dividido en backend y frontend, por tanto es necesario definir un flujo de trabajo que concluya con la integración del trabajo de cada una de las partes.

### frontend

- implementa la interfaz
- usa dummies para probar la interfaz
- espera o parte de la implementación del backend
- implementa las API calls y las añade
- comprueba la correcta integración

### backend

- implementa el servicio correspondiente
- facilita un endpoint con dicho servicio
- documenta dicho endpoint y comunica cambios del modelo si procede
- facilita petición/respuesta de prueba
- comunica la finalización al frontend

## Lanzamiento

A la hora de realizar una release, se sigue versionado semántico

- versionado semántico:
  - **x.y.z**
  - x = mayor
  - y = minor
  - z = patch
- tag
  - manual en el repositorio
- package / imagen
  - automatizado por github actions (al mergear de rama release a main)



> véase [despliegue](https://github.com/P2JN/doit/wiki/Despliegue) para obtener información sobre los entornos de despliegue
