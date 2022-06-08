## Versión

_08/06/22_ - V1.0

## Índice

- [Versión](#versión)
- [Índice](#índice)

## Plan de gestión de la integración

### Procedimiento

La integración continua del proyecto se realizara mediante github actions, a traves de pipelines lanzadas automáticamente tras la realización de commits o merges.

## Herramientas
- Github Actions: Ofreciendo una fácil implementación de integración continua en github
- Azure: Servicio de computación en la nube de microsoft donde desplegaremos nuestros entornos de producción y test del proyecto
- Codacy: Herramienta de análisis de código que promueve las buenas practicas generándoles reportes sobre la calidad del proyecto.
### Pipelines

| Nombre            | Descripción                                                           | Triggers                        |
| ----------------- | --------------------------------------------------------------------- | ------------------------------- |
| Build Backend     | Comprueba que el backend del proyecto en python compile correctamente | Commits,merges a cualquier rama |
| Build FrontEnd    | Comprueba que el frontend del proyecto en react compile correctamente | Commits,merges a cualquier rama |
| Codacy report     | Analiza la calidad del código del proyecto y genera un reporte        | Commits,merges a cualquier rama |
| Test deploy       | Despliega el proyecto en el entorno de test                           | Merge exitoso contra develop    |
| Production deploy | Despliega el proyecto en el entorno de producción                     | Merge exitoso contra main       |
