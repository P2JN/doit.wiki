## Backlog de casos de uso

Puede consultarse en la siguiente vista del proyecto: [Backlog](https://github.com/orgs/P2JN/projects/1/views/13)


## Modelo conceptual
[draw.io](https://drive.google.com/file/d/1UW3pdAxXR9LkUQMYNfwTdaSfKm7TtaLz/view?usp=sharing)
![doit drawio](https://user-images.githubusercontent.com/61872564/177054258-c6e17f1c-8877-4294-9ecf-05132fe065d2.png)

## Modelo modular

Este modelo trata de explicar la modularidad funcional dentro del conjunto de soluciones técnicas que conforman el proyecto.
[draw.io](https://drive.google.com/file/d/1UW3pdAxXR9LkUQMYNfwTdaSfKm7TtaLz/view?usp=sharing)
![doit-architecture-Modular drawio](https://user-images.githubusercontent.com/61872564/185985684-fdad7a68-c2b3-49a9-acc7-628682300ac2.png)

## Modelo arquitectónico

[draw.io](https://drive.google.com/file/d/1cbDd7Ve0Kyjpo4pVxfvSPOjJczozmeia/view?usp=sharing)
### App
![doit-architecture-App drawio (2)](https://user-images.githubusercontent.com/61872564/177201018-ddecfbcf-1757-4691-9f5e-5c4a9bf8a554.png)

### Backend

#### Intro 
La arquitectura del backend se fundamenta en una aplicación django que es un framework de alto nivel de python que ofrece un desarrollo rápido, seguro y escalable de una aplicación.Esta aplicación hace uso de dos tipos de base de datos mongoDB y postgres a continuación se detalla como se han integrado cada una de ellas:
##### Mongo
Mongo es una base de datos noSQL, documental y de código abierto. Para la integración de mongoDB con django se ha decido usar una librería python llamada mongoengine esta librería mediante el uso de otra librería llamada pymongo que adapta el orm de django para usar mongoDB y trabajar con documentos. 
##### Postgres
Postgres es una bases de datos relacional orientado a objetos y de código abierto. Para la integracion de postgres hemos hecho uso de la librería psycopg2 que conecta el ORM de django con postgres


#### Modelo
![doit-architecture-Backend drawio](https://user-images.githubusercontent.com/61872564/177054086-0cc2e00f-a113-4e28-9c3b-078bafc70862.png)

#### Subsistemas
...

#### Problemas, decisiones y soluciones
...

### Frontend

#### Intro 
...

#### Modelo
![doit-architecture-FrontEnd drawio](https://user-images.githubusercontent.com/61872564/177054110-8abb3510-adaa-42b4-9063-1d881e41f043.png)

#### Subsistemas
...

#### Problemas, decisiones y soluciones
...

## Modelo visual

Se ha elaborado un conjunto de _wireframes_ para maquetar el modelado visual de los objetivos principales. Sin embargo, estos diseños incluyen funcionalidades y detalles relevantes para los objetivos segundarios y adicionales.

Puede encontrarse en [figma](https://www.figma.com/file/b1ViArNrGfaJB8vugbbbYZ/Doit-team-library?node-id=411%3A2) 

### OP1 objetivos

[figma](https://www.figma.com/file/b1ViArNrGfaJB8vugbbbYZ/Doit-team-library?node-id=422%3A927)

![OP1 (1)](https://user-images.githubusercontent.com/47798577/177049340-36b36e90-61e1-425a-bb07-bd42160c39e6.png)


### OP2 social

[figma](https://www.figma.com/file/b1ViArNrGfaJB8vugbbbYZ/Doit-team-library?node-id=422%3A928)

![OP2](https://user-images.githubusercontent.com/47798577/177048787-f973c7ea-3161-4d10-bfeb-1b4d283af0be.png)

### OP3 plan

[figma](https://www.figma.com/file/b1ViArNrGfaJB8vugbbbYZ/Doit-team-library?node-id=422%3A929)

![OP3](https://user-images.githubusercontent.com/47798577/177048817-24adb77d-5dfc-4deb-b381-d694cb6e0dec.png)

