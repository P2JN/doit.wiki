## Índice

- [Índice](#índice)
- [Estructura de descomposición del trabajo (EDT)](#estructura-de-descomposición-del-trabajo-edt)
  - [Planificación](#planificación)
  - [Definición y diseño](#definición-y-diseño)
  - [Desarrollo](#desarrollo)
  - [Seguimiento](#seguimiento)
  - [Documentación (memoria)](#documentación-memoria)
- [Diccionario de la EDT](#diccionario-de-la-edt)
- [Criterios de aceptación del alcance](#criterios-de-aceptación-del-alcance)
  - [Documentación del proyecto](#documentación-del-proyecto)
  - [Requisitos del producto](#requisitos-del-producto)

## Estructura de descomposición del trabajo (EDT)

La carga de trabajo del proyecto está dividida en cuatro campos:

- Planificación
- Diseño
- Desarrollo
- Documentación (memoria)

### Planificación

Basándonos en el modelo de gestión de proyectos del PMBOK, se definen:

- Plan de gestión de [alcance](https://github.com/P2JN/doit/wiki/Plan-de-Gesti%C3%B3n-del-Alcance)
- Plan de gestión de [cronograma](https://github.com/P2JN/doit/wiki/Plan-de-Gesti%C3%B3n-del-Cronograma)
- Plan de gestión de [calidad](https://github.com/P2JN/doit/wiki/Plan-de-Gesti%C3%B3n-de-la-Calidad)
- Plan de gestión de [costes](https://github.com/P2JN/doit/wiki/Plan-de-Gesti%C3%B3n-de-los-Costes)
- Plan de gestión de [interesados](https://github.com/P2JN/doit/wiki/Plan-de-Gesti%C3%B3n-de-los-Interesados)
- Plan de gestión de la [integración](https://github.com/P2JN/doit/wiki/Plan-de-Gesti%C3%B3n-de-la-Integraci%C3%B3n)

### Definición y diseño

El proceso de definición y diseño del producto es iterativo y por tanto puede cambiar durante el desarrollo.

El conjunto de requisitos y casos de uso conformará el backlog del proyecto.

Se elaboraran versiones iniciales, sujetas a cambio, de los siguientes artefactos:

- Casos de uso y requisitos (issues)
  - [Historias de usuario](https://github.com/orgs/P2JN/projects/1/views/13)
- Diseño conceptual
  - [UML](https://github.com/P2JN/doit/wiki/Dise%C3%B1o#modelo-conceptual)
- Diseño [modular](https://github.com/P2JN/doit/wiki/Dise%C3%B1o#modelo-modular)
- Diseño [arquitectónico](https://github.com/P2JN/doit/wiki/Dise%C3%B1o#modelo-arquitect%C3%B3nico)
  - Tecnologías a usar
  - Interfaces de conexión
- Diseño visual
  - UI/UX [Mockups](https://github.com/P2JN/doit/wiki/Dise%C3%B1o#modelo-visual) en [figma](https://www.figma.com/file/b1ViArNrGfaJB8vugbbbYZ/Doit-team-library?node-id=411%3A2)

### Desarrollo

La gestión del desarrollo del producto se realiza siguiendo la metodología SCRUM.

Una vez tomados los requisitos y casos de uso, se tomarán las historias de usuario y se dividirán en tareas de desarrollo.

El desarrollo consistirá en la implementación de:

- casos de uso core
- casos de uso transversales
- casos de uso secundarios
- casos de uso adicionales
- correcciones, propuestas y mejoras

En cada sprint se realizará:

- Sprint planning
- Implementación de las tareas de desarrollo
- Replanificación, creación y división de tareas

### Seguimiento

Cumpliendo con el plan de calidad y la metodología de desarrollo SCRUM, se seguirá el proceso de reporte de la calidad del proyecto elaborando, para cada sprint:

- Sprint Review
  - Reporte de calidad
  - Métricas
  - Análisis del progreso
- Sprint retrospective
  - Análisis del desempeño
  - Indice de felicidad
- Próximas acciones
  - Buenas practicas
  - Lista de defectos
  - Toma de decisiones

### Documentación (memoria)

La memoria del proyecto debe incluir los siguientes elementos:

- Introducción al proyecto
- Planificación
  - Metodología
  - Planes de gestión / dirección
- Alcance
- Cronograma
- Costes
- Diseño
  - Backlog
  - Modelado conceptual
  - Arquitectura
  - UI / UX
- Desarrollo
  - Documentación de cada sprint
  - Reportes de calidad
- Cierre
  - Manual de uso
  - Conclusiones
  - Retrospectiva del proyecto
  - Posibles mejoras
- Anexos

Dichos elementos deberán estar acompañados de explicaciones y discursos narrativos que expliquen el proceso y evolución de cada parte del proyecto.

## Diccionario de la EDT

El diccionario de la EDT esta compuesto por los propios issues de github y podrá ser consultada en detalle en el [backlog del proyecto](https://github.com/orgs/P2JN/projects/1).

## Criterios de aceptación del alcance

### Documentación del proyecto

La documentación del proyecto será revisada de forma continua e iterativa, dándose por completada cuando todos los integrantes del equipo lo consideren.

### Requisitos del producto

Los requisitos y casos de uso serán introducidos en forma de issues de github, con criterios de aceptación definidos y rigurosos que indicarán cuando pueden considerarse como cumplidos.

Los issues describirán los requisitos y casos de uso mediante:

- trazabilidad
- descripción
- subtareas
- criterios de aceptación
