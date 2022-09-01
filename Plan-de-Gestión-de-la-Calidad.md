## Índice

- [Índice](#índice)
- [Estándares de calidad](#estándares-de-calidad)
- [Elementos de sujetos al plan de calidad](#elementos-de-sujetos-al-plan-de-calidad)
- [Herramientas de medición](#herramientas-de-medición)
  - [Github + Zenhub](#github--zenhub)
  - [Clockify](#clockify)
  - [Codacy](#codacy)
  - [Google Forms](#google-forms)
- [Métricas de calidad](#métricas-de-calidad)
  - [Proyecto](#proyecto)
  - [Sprint](#sprint)
- [Reporte de calidad](#reporte-de-calidad)
  - [cumplimentación de la plantilla](#cumplimentación-de-la-plantilla)
    - [objetivo del sprint](#objetivo-del-sprint)
    - [métricas](#métricas)
    - [análisis](#análisis)
    - [acciones correctivas](#acciones-correctivas)
- [Procesos de revisión](#procesos-de-revisión)
  - [documentación](#documentación)
  - [procesos de desarrollo (sprints)](#procesos-de-desarrollo-sprints)
  - [código](#código)
  - [servicios desplegados](#servicios-desplegados)

## Estándares de calidad

Se realizará seguimiento y control de la calidad de los siguientes estándares predefinidos:

- Tiempo
- Alcance
- Costes

## Elementos de sujetos al plan de calidad

El proyecto esta formado por una variedad de artefactos de los que hay que realizar un seguimiento y control para conocer su estado y así poder asegurar el cumplimiento de los estándares de calidad.

Los artefactos a controlar en nuestro proyecto son los siguientes:

- Código
- Documentos
- Procesos de desarrollo
- Servicios ofrecidos

## Herramientas de medición

### Github + Zenhub

Estimación temporal y registro del avance de las tareas.

### Clockify

Horas de trabajo por tarea y proyecto

### Codacy

Análisis de la calidad del código

### Google Forms

Encuestas de calidad a los usuarios piloto

## Métricas de calidad

### Proyecto

Se realizarán métricas en cuanto a fases del proyecto

| Métrica                         | Unidad                | Medición                              | Herramienta       |
| ------------------------------- | --------------------- | ------------------------------------- | ----------------- |
| Presupuesto Consumido           | %                     | Gastos totales / Presupuesto          | clockify + excel  |
| Desviación temporal             | horas                 | horas planificadas - horas computadas | zenhub + clockify |
| Completitud de la Documentación | capítulos completados | total - total completados             | interna           |
| Artefactos Completados          | artefactos            | nº artefactos - nº completados        | interna           |

### Sprint

| Métrica                              | Unidad      | Medición                                          | Herramienta       |
| ------------------------------------ | ----------- | ------------------------------------------------- | ----------------- |
| Desviación de PHs completados        | PHs         | PHs planificados - PHs completados                | zenhub            |
| Desviación temporal                  | horas       | horas planificadas - horas computadas             | zenhub + clockify |
| Presupuesto Consumido                | %           | Gastos totales / Presupuesto                      | clockify + excel  |
| Tendencia de la calidad del código   | code smells | Tendencia del nº de code smells total             | codacy            |
| Calidad del código                   | code smells | nº de code smells por cada tipo                   | codacy            |
| Bugs reportados por usuarios piloto  | nº reportes | Numero de bugs reportados por los usuarios piloto | google form       |
| Valoración cuantitativa del producto | pts 1-10    | Media de las valoraciones de los usuarios piloto  | google form       |

## Reporte de calidad

Los reportes de calidad corresponden con issues de sprint / iteration review.

El flujo de cumplimentación del reporte cosiste en rellenar la plantilla de issue correspondiente al sprint review.

### cumplimentación de la plantilla

La plantilla puede encontrarse [aquí](https://github.com/P2JN/doit/issues/new?assignees=&labels=review&template=review.md&title=Review+X)

[Hoja de cálculo](https://docs.google.com/spreadsheets/d/1cyElJffM4sx78WEbIoMl_HFGFOvduX55lYI-2EnaM2I/edit?usp=sharing) para la automatización de los cálculos

#### objetivo del sprint

1. se toman los objetivos del sprint y se indica si han sido completados o no

#### métricas

1. consultar los proveedores de métricas automáticas
2. rellenar las métricas recabadas en el sprint review
3. cálculos de tendencias / varianzas automatizadas (excel)
4. introducir imágenes de tendencias

#### análisis

Tras la recolecta de métricas se realiza:

1. Añadir un informe de interpretación y justificación de los resultados.
2. Valorar la situación del proyecto e indicar posibles riesgos.

#### acciones correctivas

Tras el análisis de métricas se podrán definir acciones correctivas a tomar:

1. Identificar los motivos de riesgo
2. Propuesta de acciones correctivas
3. Decisión de la solución a aplicar.
4. Revisión del estado de la acción tomada en el próximo reporte de calidad.
5. Cierre o repetición del ciclo correctivo.

## Procesos de revisión

### documentación

Se llevara a cabo el siguiente proceso de análisis de la documentación:

1. Se realizara un seguimiento del proceso a través de github
2. Cuando se finalice el documento deberá pasarse a la columna review con unos breves comentarios sobre los elementos a tener en cuenta en la revisión
3. El revisor de la tarea revisara el documento asegurando de que el contenido es acorde a lo expresado en la tarea
4. Tras la revisión podrán ocurrir dos cosas se cierra la tarea finalizando asi la review o se escriben comentarios solicitando comentarios en la documentación

### procesos de desarrollo (sprints)

Se llevara a cabo el siguiente proceso de análisis del desarrollo:

1. Tras cada iteración se recopilaran los informes de clockify, codacy y github.
2. A través de los informes se realizaran los cálculos de las métricas de calidad mencionadas anteriormente.
3. Se analizaran los informes y las métricas de calidad para comprobar si se siguen los estándares de calidad del proyecto.

### código

Se llevara a cabo las siguientes medidas para asegurar la calidad del código:

- Se revisaran semanalmente las métricas de calidad de código de codacy generando tareas para la solución de los code smells importantes
- Se realizara revisión por pares de las pull request donde la persona asignada como revisor deberá comprobar si el código cumple la calidad esperada pudiendo solicitar cambios en la misma
- Se hará uso de módulos de formato para el formateo automático del código tales como _prettier_
- Se hará uso de módulos de _linting_ para comprobar si el código cumple con normas de código predefinidas, por ejemplo _eslint_.
- En el frontend se gestionara el orden y la organización de los _imports_ de cada archivo.

### servicios desplegados

Se llevara a cabo las siguientes medidas para asegurar la calidad de los servicios desplegados:

- Revisión continua de los usuarios piloto en cada release, pudiendo poner incidencias en github si fuera necesario
- Probar las funcionalidades de la aplicación, a través de tests ejecutados por la herramienta de integración continua de github
- Revisión continua de los desarrolladores
