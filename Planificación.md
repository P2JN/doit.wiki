# Plan de Dirección

# Plan de Gestión de la Calidad

## Estándares de calidad
El proyecto deberá cumplir con una serie de estándares de calidad predefinidos para poder asegurar la calidad del mismo.
Estos estándares son el cumplimiento de siguientes puntos:
- Planificación temporal del proyecto
- Alcance del proyecto
- Costes del proyecto
- Validación del proyecto

## Elementos de sujetos al plan de calidad
El proyecto esta formado por una variedad de artefactos de los que hay que realizar un seguimiento y control para conocer su estado y si cumplen con nuestros estándares de calidad. 
Los artefactos a controlar en nuestro proyecto son los siguientes:
- Documentación
- Procesos de desarrollo
- Código
- Servicios desplegados
## Herramientas para la gestión de la calidad
- Clockify
- Github
- Codacy
## Métricas de calidad
| Métrica                               | Unidad          | Medición |
| --                                    | --              | --       |
| Completitud de Sprint                 | % realizado     | Puntos de historia completados / Puntos de historia a realizar    |
|Cantidad de presupuesto gastado        | % gastado       |Presupuesto gastado / Presupuesto |
|Desviación de los puntos de historia   | horas           | Sumatorio de los puntos de historia completados - Sumatorio de los puntos de historia sin completar|
|Desviación temporal de la planificación| horas           | horas planificadas - horas realizadas|
|Tendencia de la calidad del código     | code smells     | Tendencia del sumatorio de los code smells severos |
| Disponibilidad de los servicios       | %disponibilidad | media de las horas del día en las que esta disponible/24 * 100|
 
## Procesos de medición de la calidad
Los procesos de medición de la calidad se realizaran según el artefacto a medir:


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

## Procesos de calidad
### Auditoría de la calidad
Para auditar la calidad del proyecto tras cada  iteración o por razones extraordinarias se seguirá el siguiente proceso:
1.Se recopilaran los informes de clockify, codacy y github. 
2. Tras la recepción de la información necesaria para el cálculo de las métricas de calidad se desarrollar un informe donde se recojan junto una interpretación de las mismas.
3.Este informe será analizado por los directores del proyecto los cuales deberán evaluar si la calidad del proyecto peligra o no, pudiendo llevarse a cabo un proceso de acciones correctivas.
### Acciones correctivas
Cuando la calidad del proyecto se vea comprometida se llevará a cabo este proceso:
1. Se revisarán los informes de calidad de auditorías anteriores para descubrir el origen de los diferentes problemas de calidad que se tengan. Si estos no resultan claros se podrá realizar una auditoría extraordinaria. 
2. Se realizará una reunión exponiendo las diferentes causas y soluciones.
3. Se aplicará la solución de forma urgente para evitar un mayor descenso en la calidad del proyecto.
4. Pasado un tiempo pertinente se realizará una nueva auditoría de la calidad.
5. Para acabar se analizaron los informes de calidad pudiendo ocurrir dos alternativas:
- Los informes muestran que el problema se ha  solucionado y el proyecto vuelve a tener una buena calidad esperada
- Los informes muestran que el problema persiste y por tanto se volverán a realizar acciones correctivas



## Version

_06/03/22_ - V0.1 