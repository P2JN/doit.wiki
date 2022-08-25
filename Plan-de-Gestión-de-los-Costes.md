> Nota: en el ámbito de los costes, se realizan estimaciones de salarios y precios de servicios a usar, sin embargo, este proyecto tiene un presupuesto/gasto real de 0€, el objetivo de este documento recae en la gestión temporal (principal recurso a gastar)

## Versión

_13/06/22_ - V0.3 - Draft con comentarios

## Índice

- [Versión](#versión)
- [Índice](#índice)
- [Recursos](#recursos)
- [Seguimiento](#seguimiento)
  - [Proyecto](#proyecto)
  - [Desarrollo](#desarrollo)
  - [Herramientas](#herramientas)
- [Umbrales objetivo](#umbrales-objetivo)
- [Revision](#revision)
- [Estimación Inicial](#estimación-inicial)
  - [Proyecto](#proyecto-1)
  - [Desarrollo](#desarrollo-1)
  - [Seguimiento y Control](#seguimiento-y-control)
  - [Cierre](#cierre)

### Recursos

Para poder llevar a cabo un correcto seguimiento se identifican a continuación los elementos de nuestro proyecto que incurren en costes:

| Recurso                     | Medición del coste                                  |
| --------------------------- | --------------------------------------------------- |
| Salario Dirección           | Horas registradas × salario (16 €/h)                |
| Salario Desarrollo          | Horas registradas × salario (12 €/h)                |
| Licencias                   | Coste integro del servicio                          |
| Amortización de ordenadores | Calculo de las amortizaciones durante el desarrollo |
| Despliegue en la nube       | Meses de uso × Precio mensual                       |
| Energía consumida           | Precio medio de la luz × consumo de los equipos     |
| Dominio web                 | Coste dominio azure                                 |
| Campaña publicitaria        | Coste de la campaña de lanzamiento de la aplicación |

### Seguimiento

Se llevara a cabo un seguimiento de los costes a dos escalas sobre los recursos especificados en este plan:

#### Proyecto

Se desglosarán los costes totales del proyecto en cada una de sus fases:

- Inicio
- Planificación
- Desarrollo + Control y Seguimiento
- Cierre

Al finalizar cada fase se calculará la desviación de coste y se analizará para poder asegurar que el proyecto no se desvié de los costes planificados, asegurando así que se cumple la planificación inicial de costes.

#### Desarrollo

Se desglosarán los costes en los distintos sprints de desarrollo:

- Diseño (2 semanas)
- S1 - MVP (3 semanas)
- S2 (2 semanas)
- S3 (2 semanas)

Al finalizar cada sprint se calculará la desviación de coste y se tomaran las acciones pertinentes para que el proyecto se mantenga en el rango de costes planificado.

#### Herramientas

Para realizar dicho seguimiento se hará uso de excel, automatizando el procesamiento de la información recopilada por las diferentes herramientas de seguimiento y se realizarán automáticamente los cálculos pertinentes.

### Umbrales objetivo

A nivel de fases, se establecen umbrales porcentuales máximos:

| Fase                  | Proyecto | Umbral       |
| --------------------- | -------- | ------------ |
| Inicio                | 2.5 %    | + **0.5 %**  |
| Planificación         | 5 %      | + **2 %**    |
| Desarrollo            | 76.3 %   | + **2 %**    |
| Seguimiento y Control | 9.2 %    | + **2 %**    |
| Cierre                | 7 %      | + **5 %**    |
| Total                 | 100 %    | + **11.5 %** |

Generando en total un margen de emergencia de:

- **69 h**
- **1056 €**

### Revisión

Posteriormente realizaremos la fase de análisis y próximas acciones en las auditorías de calidad, pudiéndose aplicar acciones correctivas a consecuencia de los mismos.

Como se especifica en el plan de gestión de la calidad, se llevaran a cabo al final de cada sprint y se recopilarán una serie de datos que nos permitirán conocer el estado actual de los costes del proyecto.

### Estimación Inicial

A continuación se desarrolla una primera estimación sobre los costes del proyecto:

#### Proyecto

A continuación se lista una primera estimación de cada recurso a lo largo del proyecto:

| Recurso               | Costes del Proyecto                                                                     | Total          |
| --------------------- | --------------------------------------------------------------------------------------- | -------------- |
| Salario Dirección     | 140h × 16 (€/h)                                                                         | 2240 €         |
| Salario Desarrollo    | 460h × 12 (€/h)                                                                         | 5520 €         |
| Licencias             | PyCharm, 107.69 (€/Año)                                                                 | 107.69 €       |
| Equipo                | 2 x (PC 1200€ + Monitor 200€ + Periféricos 100€)                                        | 3000 €         |
| Despliegue en la nube | 1 (mes) × 81,84 (€/mes)                                                                 | 81,84 €        |
| Energía consumida     | 0.2157 (€/kWh) × 0,88 (kWh) × 600 (h)                                                   | 113.89 €       |
| Dominio web           | 1 (€/mes) × 3 meses de desarrollo y revisión                                            | 3 €            |
| Publicidad            | 10k impresiones × (5€ CPM Instagram + 3€ CPM Twitter + 5€ CPM Tiktok + 2€ CPM Facebook) | 150 €          |
| Lanzamiento           | Evento de lanzamiento (1500€)                                                           | 1500 €         |
| **Total**             | - - -                                                                                   | **12716,42 €** |

#### Desarrollo

Tomando los 6000 € (500h) destinados al desarrollo, se planifica que se gasten conforme a su duración:

| Fase      | Duración  | Horas estimadas | Coste estimado |
| --------- | --------- | --------------- | ------------- |
| Diseño    | 2 semanas + ext* | 100 h           | 1320 €        |
| S1 - MVP  | 3 semanas + ext* | 190 h           | 2400 €        |
| S2        | 2 semanas | 90 h            | 1200 €        |
| S3        | 2 semanas | 80 h            | 1080 €        |
| **Total** | 9 semanas | 460 h           | **5520 €**    |

> ext* = tiempo externo dedicado al desarrollo base del backend y base de datos de la aplicación durante la fase de planificación para poder presentarlo como proyecto de otra asignatura (CBD)

#### Seguimiento y Control

Tras las fases de inicio y planificación se realizarán tareas de seguimiento y control con el rol de dirección.

Se estiman: 55h × 16 (€/h) = **880 €**

#### Cierre

Tras el desarrollo, el seguimiento y el control se deberá documentar el cierre y la memoria del proyecto, así como, preparar la presentación.

Se estiman: 40h × 16 (€/h) = **640 €**