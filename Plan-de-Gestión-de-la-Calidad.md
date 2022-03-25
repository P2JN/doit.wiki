## Version

_06/03/22_ - V0.1

_25/03/22_ - V0.2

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
| Completitud de la Documentación | capitulos completados | PHs planificados - PHs completados    | interna           |
| Artefactos Completados          | artefactos            | nº artefactos - nº completados        | interna           |

### Sprint

| Métrica                              | Unidad      | Medición                                         | Herramienta       |
| ------------------------------------ | ----------- | ------------------------------------------------ | ----------------- |
| Desviación de PHs completados        | PHs         | PHs planificados - PHs completados               | zenhub            |
| Desviación temporal                  | horas       | horas planificadas - horas computadas            | zenhub + clockify |
| Presupuesto Consumido                | %           | Gastos totales / Presupuesto                     | clockify + excel  |
| Tendencia de la calidad del código   | code smells | Tendencia del nº de code smells total            | codacy            |
| Calidad del código                   | code smells | nº de code smells por cada tipo                  | codacy            |
| Bugs reportados por usuarios pilotos | nº reportes | Numero de bugs reportados por los usarios piloto | google form       |

## Proceso de reporte

#TODO: redactar

Review issue -> consultar fuentes de metricas -> cumplimentar una plantilla de reporte

dividir el review issue en proyecto, iteración y sprint e indicar las métricas

análisis, discusión y proximas acciones

### plantilla

#TODO: partes y como se cumplimentan

### metricas

1. plantilla de reporte
2. calculos de tendencias / varianzas automatizadas (excell)

### gráficas

#### sobre el sprint

1. bundown
2. tendencia de calidad codacy

#### sobre el proyecto

1. nota de calidad de código
2. ... ?

### análisis

Se deberá ...

#TODO: simplificar

Para auditar la calidad del proyecto tras cada iteración o por razones extraordinarias se seguirá el siguiente proceso:

1. Se recopilaran los informes de clockify, codacy y github.
2. Tras la recepción de la información necesaria para el cálculo de las métricas de calidad se desarrollar un informe donde se recojan junto una interpretación de las mismas.
3. Este informe será analizado por los directores del proyecto los cuales deberán evaluar si la calidad del proyecto peligra o no, pudiendo llevarse a cabo un proceso de acciones correctivas.

### acciones correctivas

Se deberá ...
#TODO: simplificar

Cuando la calidad del proyecto se vea comprometida se llevará a cabo este proceso:

1. Se revisarán los informes de calidad de auditorías anteriores para descubrir el origen de los diferentes problemas de calidad que se tengan. Si estos no resultan claros se podrá realizar una auditoría extraordinaria.
2. Se realizará una reunión exponiendo las diferentes causas y soluciones.
3. Se aplicará la solución de forma urgente para evitar un mayor descenso en la calidad del proyecto.
4. Pasado un tiempo pertinente se realizará una nueva auditoría de la calidad.
5. Para acabar se analizaron los informes de calidad pudiendo ocurrir dos alternativas:

- Los informes muestran que el problema se ha solucionado y el proyecto vuelve a tener una buena calidad esperada
- Los informes muestran que el problema persiste y por tanto se volverán a realizar acciones correctivas

#TODO: mover a parte de plantilla:

## Procesos de aseguramiento de la calidad

### Documentación

Se llevara a cabo el siguiente proceso de análisis de la documentación:

1. Se realizara un seguimiento del proceso a través de github
2. Cuando se finalice el documento deberá pasarse a la columna review con unos breves comentarios sobre los elementos a tener en cuenta en la revisión
3. El revisor de la tarea revisara el documento asegurando de que el contenido es acorde a lo expresado en la tarea
4. Tras la revisión podrán ocurrir dos cosas se cierra la tarea finalizando asi la review o se escriben comentarios solicitando comentarios en la documentación

### Procesos de desarrollo(Iteraciones)

Se llevara a cabo el siguiente proceso de análisis del desarrollo:

1. Tras cada iteración se recopilaran los informes de clockify, codacy y github.
2. A través de los informes se realizaran los cálculos de las métricas de calidad mencionadas anteriormente.
3. Se analizaran los informes y las métricas de calidad para comprobar si se siguen los estándares de calidad del proyecto.

### Código

Se llevara a cabo las siguientes medidas para asegurar la calidad del código:

- Se revisaran semanalmente las métricas de calidad de código de codacy generando tareas para la solución de los code smeels importantes
- Se realizara revisión por pares de las pull request donde la persona asignada como revisor deberá comprobar si el código cumple la calidad esperada pudiendo solicitar cambios en la misma

### Servicios desplegados

Se llevara a cabo las siguientes medidas para asegurar la calidad de los servicios desplegados:

- Revisión continua de los usuarios piloto en cada relase, pudiendo poner incidencias en github si fuera necesario
- Testeo de las funcionalidades de la aplicación, a través de test ejecutados por la herramienta de integración continua de github
- Revisión continua de los desarrolladores
