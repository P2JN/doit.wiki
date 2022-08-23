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
La arquitectura del backend se fundamenta en una aplicación django y en su integración mediante el uso de librerías python con las bases de datos mongoDB y Postgresql. A continuación procedemos a detallar cada una de ellas:
##### Django
Django es un framework de alto nivel de python que ofrece un desarrollo rápido, seguro y escalable de una aplicación. Además traduce modelos de base de datos a objetos python para facilitar su tratamiento.

En nuestra aplicación Django orquesta el funcionamiento de la API Rest mediante intermediarios cómo, su ORM, Psycopg2, MongoEngine y DjangoRestFramework.
##### Mongo
Es una base de datos noSQL, documental y de código abierto. MongoDB almacena, gestiona y ofrece los datos de nuestra aplicación.

En nuestra aplicación mongo se encarga de almacenar todo el modelado conceptual de la aplicación y es la base de datos principal a la que le van a a llegar la mayoría de consultas.

Para la integración de mongoDB con django se ha decido usar una serie de librerías que nos han servido como intermediarios para adaptar las funcionalidades basicas ofrecidas por django a una base de datos no sql como es mongo:
###### DjangoRestFramework + MongoEngine 
DjangoRestFramework ofrece la posibilidad de crear una API Rest mediante el framework web de DJango.

MongoEngine ofrece una librería que compatibiliza el uso de modelos basados en documentos con DjangoRestFramework.

En nuestra aplicación, DjangoRestFramework MongoEngine se encarga de ofrecer y gestionar los servicios Rest de la API.

###### MongoEngine
Es una librería que sirve de auxiliar al ORM de Django. Ofrece un mapeado entre objeto y documento (ODM) para trabajar con MongoDB en Python.

Además, MongoEngine posee una extensión que permite trabajar con el Django haciendo que se puedan seguir usando operaciones que facilitan el desarrollo web como son los queryset.

En nuestra aplicación, mediante PyMongo, MongoEngine sirve de intermediario para facilitar la  comunicación con MongoDB y se encarga de traducir los documentos de la bd para que Django, mediante su ORM, pueda tratarlos como objetos python.
###### PyMongo
Es una librería que contiene las herramientas básicas para que Python pueda interactuar con la base de datos de MongoDB.

En nuestro proyecto aunque no la usemos directamente, está siendo usada por MongoEngine.

##### Postgresql
Postgresql es una bases de datos relacional orientado a objetos y de código abierto.

En nuestra aplicación Postgresql es el encargado de almacenar información de autentificación del usuario, tokens de usuario de aplicaciones de terceros, configuraciones con Apis externas y demás configuraciones de otras librerías que necesitan hacer uso de este tipo de base de datos para trabajar con ellas. 

Para la integración de Postgresql hemos hecho uso de la librería psycopg2 que driver de base datos que permite a Django generar cursores e interactuar con la base de datos.

#### Modelo
![doit-architecture-Backend drawio](https://user-images.githubusercontent.com/61872564/186218562-46eaf7f2-669e-4669-8b1c-711b863d8d31.png)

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

