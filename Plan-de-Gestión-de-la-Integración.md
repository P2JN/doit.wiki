## Versión

_11/06/22_ - V0.2

## Índice

- [Versión](#versión)
- [Índice](#índice)
- [Procedimiento](#procedimiento)
- [Herramientas](#herramientas)
- [Pipelines](#pipelines)

## Procedimiento

Tanto la integración continua como el despliegue continuo del proyecto se orquestarán mediante **Github actions**, a través de pipelines que serán lanzadas automáticamente tras la realización de commits o merges sobre determinadas ramas.

Dichas pipelines se encargarán de realizar tareas de **construcción**, **testeo**, **monitorización** y **despliegue** de la aplicación.

## Herramientas

- **Github Actions**: Ofreciendo una fácil implementación de integración continua en github
- **Azure**: Servicio de computación en la nube de microsoft donde desplegaremos nuestros entornos de producción y test del proyecto
- **Codacy**: Herramienta de análisis de código que promueve las buenas practicas generándoles reportes sobre la calidad del proyecto.

## Entornos

| Nombre | Descripción | URL |
|   ---  | ---         | --- |
| local  | entorno local de desarrollo, desplegado manualmente   | localhost |
| test   | entorno de pruebas, con la versión de la rama develop | test.x.y  |
| prod   | entorno en producción, con la versión de la rama main | x.y       |


## Workflows

| Nombre         | Descripción                                         | Triggers                         |
| -------------- | --------------------------------------------------- | -------------------------------- |
| Build Backend  | Construcción y testeo del backend (python)          | Commits, merges a cualquier rama |
| Build Frontend | Construcción y testeo del frontend (ts)             | Commits, merges a cualquier rama |
| Codacy report  | Monitorización del coverage y la calidad del código | Commits, merges a cualquier rama |
| Test deploy    | Despliegue en el entorno de pruebas (test)          | Merge exitoso contra develop     |
| Prod deploy    | Despliegue en el entorno de producción (prod)       | Merge exitoso contra main        |
