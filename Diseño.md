## Backlog de casos de uso

Puede consultarse en la siguiente vista del proyecto: [Backlog](https://github.com/orgs/P2JN/projects/1/views/13)

## Modelo conceptual

[draw.io](https://drive.google.com/file/d/1UW3pdAxXR9LkUQMYNfwTdaSfKm7TtaLz/view?usp=sharing)
![doit drawio](https://user-images.githubusercontent.com/47798577/186732289-efaafc5c-b23f-43e4-b707-447d944d2b23.png)


## Modelo modular

Este modelo trata de explicar la modularidad funcional dentro del conjunto de soluciones técnicas que conforman el proyecto.

[draw.io](https://drive.google.com/file/d/1UW3pdAxXR9LkUQMYNfwTdaSfKm7TtaLz/view?usp=sharing)

![doit-architecture-Modular drawio](https://user-images.githubusercontent.com/61872564/186482425-1441497a-6bae-4c07-b4e5-f6fc1b03df88.png)

### Módulos
- Stats: Encargado de calcular y de almacenar las estadística del usuario
- Asistant: Encargado de generar mensajes para ayudar o dar información relevante a los usuario
- Goals: Encargado de almacenar y procesar la información relacionada con las metas y los progresos
- Media: Encargado de almacenar archivos multimedia y para poder relacionarlos con otros modelos 
- FrontEnd : Encargado de servir el template de React al resto de la aplicación

## Modelo arquitectónico

[draw.io](https://drive.google.com/file/d/1cbDd7Ve0Kyjpo4pVxfvSPOjJczozmeia/view?usp=sharing)

### App

#### Intro

La arquitectura de Doit se fundamenta en una aplicación django y en su integración mediante el uso de librerías python con las bases de datos mongoDB y Postgresql.

#### Modelo

![doit-architecture-App drawio (2)](https://user-images.githubusercontent.com/61872564/177201018-ddecfbcf-1757-4691-9f5e-5c4a9bf8a554.png)

#### Subsistemas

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

En nuestra aplicación, mediante PyMongo, MongoEngine sirve de intermediario para facilitar la comunicación con MongoDB y se encarga de traducir los documentos de la bd para que Django, mediante su ORM, pueda tratarlos como objetos python.

###### PyMongo

Es una librería que contiene las herramientas básicas para que Python pueda interactuar con la base de datos de MongoDB.

En nuestro proyecto aunque no la usemos directamente, está siendo usada por MongoEngine.

##### Postgresql

Postgresql es una bases de datos relacional orientado a objetos y de código abierto.

En nuestra aplicación Postgresql es el encargado de almacenar información de autentificación del usuario, tokens de usuario de aplicaciones de terceros, configuraciones con Apis externas y demás configuraciones de otras librerías que necesitan hacer uso de este tipo de base de datos para trabajar con ellas.

Para la integración de Postgresql hemos hecho uso de la librería psycopg2 que driver de base datos que permite a Django generar cursores e interactuar con la base de datos.

### Backend

#### Intro

El backend de la aplicación se basa en una APIs rest implementada mediante el framework python de desarrollo llamado Django, que permite desarrollar una aplicación rápida, segura y escalable de forma sencilla.

Para la arquitectura de la aplicación se sigue una estructura por módulos en los que las diferentes funcionalidades de la aplicación se encuentran divididos en paquetes de código python.
En cada módulo se sigue un patrón de diseño ampliamente conocido que es el modelo MVC(Modelo vista controlador). En cada módulo se define el modelo, el controlador y aunque no se implemente una vista para cada módulo, Django esta sirviendo una aplicación react como template para todos los módulos.
Consiguiendo con esta estructura una mayor simplicidad y división de responsabilidades dentro de la aplicación.

> La arquitectura y los subsistemas son detallados a continuación

#### Modelo

![doit-architecture-Backend drawio](https://user-images.githubusercontent.com/61872564/186218562-46eaf7f2-669e-4669-8b1c-711b863d8d31.png)

#### Subsistemas

##### Organización

La estructura del backend parte de la división de responsabilidades y el desarrollo de funcionalidades independientes de manera modular, por lo tanto se ha llevado a cabo un módulo para cada funcionalidad necesaria en el aplicación, donde se han definido los siguientes elementos:

- Models: Donde se almacenaran los modelos de los documentos relacionados con el módulo
- Serializers: Donde se describirá como se deserializará y serializará los objetos python a json.
- Tests: Donde se almacenarán los test relacionados con el módulo, principalmente los test de las views.
- Views: Donde se almacenará el código de los controladores RESTfull relacionados con el módulo, sobre todo operaciones CRUD sobre modelos definidos en el archivo models y endpoints personalizados de estos modelos

Además se prevén paquetes python auxiliares al desarrollo:
- Utils: donde se generará un archivo .py por utilidad requerida. En cada archivo de utilidad se generan funciones ampliamente usadas por los módulos para fomentar la reutilización de código.
- Auth: donde se generan utilidades necesarias para la autentificación en la aplicación.

##### ModelViewSet

En el desarrollo de las APIs de los diferentes modelos se utilizará la librería de Django restframework, que ofrece una utilidad llamada model viewSet la cual implementa de manera sencilla y en pocas líneas de código operaciones CRUD del modelo que se necesite. Además ofrece la posibilidad de implementar procesos adicionales personalizados, permitiendo así alterar o añadir operaciones.

##### Autentificación

En la autentificación se ha tomado la decisión de usar la librería allAuth, que nos permitirá una gestión sencilla y rápida de los tokens de las aplicaciones externas y una autentificación más robusta en la aplicación. Para hacer uso de esta librería era necesario el uso de PostgreSQL como base de datos de autentificación.
Para poder integrar AllAuth al uso de mongoDB se va a realizar una gestión de usuarios personalizada que permita relacionar ambas entidades en todo momento, así se podrá acceder tanto a los datos de mongo relacionados con el usuario como a los tokens de APIs externas.

##### Notificaciones

Se realizará un archivo de utilidades donde se implementarán funciones que ofrezcan generación de notificaciones personalizadas en base al usuario.
En cada endpoint en el que se necesite notificar al usuario sobre cualquier información sobre la entidad con la que se este operando, se desarrollara una implementación personalizada del modelViewSet que genere una notificación para el usuario.

Para la integración de esta funcionalidad con el frontend se ha tomado la decisión de notificar en tiempo real solo las notificaciones en las que el destinatario sea el mismo que esta interactuando con la aplicación por ejemplo: crear una nueva meta, registrar un progreso..
En cambio para las notificaciones recibidas por otros usuarios simplemente se almacenarán y cuando el usuario acceda de nuevo podrá apreciar que tiene notificaciones nuevas por ejemplo: un usuario te ha dado like, un usuario te ha seguido...

##### Logros

Se desarrollara un archivo de utilidades donde se implementarán funciones que generen una relación entre el usuario y el logro.

Para cada endpoint en el que sea necesario se realizara una implementación personalizada del modelViewSet relacionado con la entidad implicada que llamará a la función que necesite del archivo de utilidades.

Los logros se generarán en un populate inicial donde se definirán todos los logros de la aplicación. Este populate debe realizarse cada vez que se inicien de cero las bases de datos de la aplicación, ya que si no se puebla la base de datos de logros podría llevar a situaciones inconsistentes del sistema, sobre todo en el front de la aplicación.

##### Sistema de recomendaciones

Debido a que doit es en gran parte una aplicación en la que el ámbito social se encuentra muy presente, se ha decido desarrollar un sistema de recomendación en python a partir de los datos almacenados en la base de datos de mongoDB. Se pretende principalmente desarrollar recomendaciones de las tres entidades más importantes de la aplicación:

- Users
- Goals
- Posts

Para este propósito se pretende desarrollar una serie de endpoints personalizados a los módulos correspondientes a estas entidades, que serian Goals y Social. Estos endpoints solo ofrecerían la operación GET y en ellos se realizará la lógica personalizada necesaria para dar una recomendación en base al usuario y los datos almacenados relacionados con este. Se espera que esta implementación resulte bastante costosa en términos de rendimiento ya que el número de operaciones a realizar es bastante grande y más debido a las operaciones relaciones sobre mongoDb, las cuales resultan muy costosas debido a que es una base de datos noSQL. Por ello se van a limitar estas operaciones de base de datos para que solo consulte un número limitado de datos y siempre priorizando los datos más actualizados.

##### Gestión de permisos

Para la gestión de permisos se va a seguir una estructura por interceptores de los diferentes endpoints de la aplicación, para ello se utilizara la clase que implementa interceptores de permisos personalizados de Django Rest Framework llamado permissions.

Se pretende desarrollar/utilizar interceptores de seguridad generales para todas las vistas de dos tipos:

- IsAuthenticated: Este es un interceptor que ya posee Django Rest Framework el cual permite comprobar si el usuario que accede al endpoint esta logeado.
- IsOwnerOrReadOnly: Este interceptor será un interceptor personalizado que comprobará si el usuario tiene permisos para operar con el recurso al que está intentando acceder.

Por último se desarrollarán más interceptores personalizados según la necesidades especiales de los endpoints, ya que es posible que en cuanto a permisos muchos de ellos posean una lógica compleja o diferente a los de la mayoría.

##### Integración con aplicaciones de terceros

Con el uso y la adaptación de la librería de AllAuth pretendemos poder autentificarnos en APIs externas de terceros, para poder acceder a información extra sobre el usuario y ofrecer otros métodos de login como es el login a través de google.

Sobre todo AllAuth nos ofrece una gestión del token completamente automatizada ya que la librería se encargaría de solicitarlo, almacenarlo, refrescarlo.. Además se integra muy bien con la autentificación nativa de Django.

Para implementar la integración con otras aplicaciones se harán uso de estos tokens pudiéndose acceder a ellos a través de la relación con el usuario desde las vistas que los necesiten.

Además se prevé almacenar gran parte de esta información para aconsejar al usuario y ofrecer diversas métricas.

#### Problemas, decisiones y soluciones

##### AllAuth

AllAuth es uno de los mayores inconvenientes en el backend aunque esta sea una librería muy completa tiene muchas incompatibilidades debido a que su uso esta pensado para un sistema Django usando una base relacional y sin APIRest.

A pesar de estas dificultades AllAuth es la única librería que ofrece múltiples facilidades para integrar con tantos sistemas externos diferentes,
debido a esto se decidió usar PostgresSQL para almacenar toda la información de autentificación y MongoDB para almacenar el resto de datos.
Además para la incompatibilidad de AllAuth con las APIRest se usará una librería llamada dj-rest-auth que adapta la autentificación de allAuth a rest.

##### Notificaciones personalizables y poco invasivas

La implementación de las notificaciones resulta problemática, ya que para notificar de la modificación de una entidad o recurso es necesario alterar la lógica que siguen las operaciones CRUD y añadir código. Por tanto se decidió implementarlo de la forma más sencilla y reutilizable que se pudiera pero sin perder ese grado de personalización que queríamos obtener en las notificaciones.

Tras investigar la problemática se encontró que la lógica de los modelViewSet podía ser sobrescrita permitiéndonos así hacer una modificación menos invasiva a las operaciones CRUD de los diferentes modelos.

##### Operaciones costosas en las recomendaciones

Otro inconveniente fue la implementación del sistema de recomendaciones, ya que buscábamos unas recomendaciones lo más precisas posibles sin que estas afectaran demasiado al rendimiento de la aplicación.
Por ello se decidió limitar las consultas a base de datos accediendo a un número limitado de datos y siempre priorizando los más actuales. Además se procurará solicitar los datos necesarios a base de datos y después operar sobre los mismos para evitar usar muchas querys que pidan elementos similares.

### Frontend

#### Intro

El _frontend_ de la aplicación se basa en una SPA ( _Single Page Application_ ) implementada mediante _react_, una ampliamente conocida libería para desarrollar _UIs_ dinámicas muy interactivas.

Además todo el código será escrito en _typescript_ fomentando así una base de código más limpia, fiable, mantenible y legible mediante la definición y uso de tipos.

Para la arquitectura de la app se hace y hará uso de muchos modulos, liberías y componentes que facilitan una estructura modular basada en las guías del diseño atómico, la separación de responsabilidades y el principio _DRY_ ( _Do not Repeat Yourself_ )

Se trata así de hacer que los componentes de interfaz solo hagan uso de la lógica externa implementada en los citados servicios o configuraciones, consiguiendo una separación de responabilidades entre la gestión lógica de los datos y la visualización de los mismos.

> La arquitectura y los subsistemas son detallados a continuación

#### Modelo

![doit-architecture-FrontEnd drawio](https://user-images.githubusercontent.com/61872564/177054110-8abb3510-adaa-42b4-9063-1d881e41f043.png)

#### Subsistemas

La estructura básica del proyecto frontend parte de:

- Carpeta de componentes funcionales siguiendo el las guías de [_Atomic Design_](https://bradfrost.com/blog/post/atomic-web-design/):
  - átomos
  - Moléculas
  - Organismos
  - _Templates_
- Carpeta anexa para las principales Páginas de la app
- Carpeta anexa para el _layout_ base de la app
- Carpetas anexas para diferentes servicios o configuraciones de las que hará uso la interfaz de usuario
  - `routes`: Configuraciones de enrutado, de forma que el enrutado dinámico de la app pueda ser usado de forma directa
  - `services`:Servicios de obtención de datos mediante llamadas a la API de Django
  - `types`: Tipos de datos ( _typescript_ ), definidos para facilitar el uso de dichos datos y para preever errores
  - `utils`: Herramientas y funciones útiles y reutilizables en cualquier parte de la app
  - `style`: Configuraciones de estilos y liberías de componentes, para establecer un sistema de diseño y un tema base que se aplica a toda la interfaz
  - `auth`: Configuración y servicios de autenticación, manteniendo y ofreciendo la sesión del usuario además de la posibilidad de acceso y registro en la app
  - `store`: Configuración y servicios de almacenamiento de variables de estado que son usadas en distintas partes de la app
- Componentes internos de gestión:
  - `errorHandler`: Gestor de errores mediante interceptores de peticiones http
  - `notificationProvider`: Proveedor de notificaciones, hace uso de interceptores y almacenamiento de variables de estado

Cada carpeta corresponde con un módulo o subsistema de la aplicación y contiene un arhivo `index.ts` que define la interfaz de exportación de dicho modulo.

##### Componentes funcionales

- Módulos usados: _tailwind_ / _mui_ / _mui-icons_ / _react-slider_ / ...
- carpeta: `frontend/src/components`

La carpeta de componentes está estructurada según las guías de diseño [_Atomic Design_](https://bradfrost.com/blog/post/atomic-web-design/)

Internamente y mediante el uso de librerías se obtienen componentes funcionales y/o visuales estructurados tal que:

- `Átomos`: Componentes que representan una unidad de información, como un botón, una imagen, un texto, etc.
- `Moléculas`: Componentes que hacen uso de 2 o 3 átomos para representar un conjunto de información altamente interrelacionado.
- `Organismos`: Componentes que hacen uso de un conjunto de moléculas y/o átomos para representar información elaborada y relacionada, así como, la interacción del usuario con la misma.
- `Templates`: Componentes que hacen uso de un conjunto de organismos para representar un fragmento funcional o un conjunto visual estructurado de la aplicación que se repite numerosas veces en el mismo

##### Páginas

- carpeta: `frontend/src/pages`

Siguiendo con el trabajo realizado en la carpeta de componentes, se mantine de forma anexa el conjunto de páginas que conforman la aplicación.

Esta estructura finaliza el seguimiento de las guías de diseño [_Atomic Design_](https://bradfrost.com/blog/post/atomic-web-design/) pero se mantiene de forma separada para agilizar el acceso al desarrollador y facilitar un módulo independiente desde el que importar las páginas.

> Nota: el orden de los _imports_ en los archivos es relevante para la calidad y legibilidad del código

##### Layout

- carpeta: `frontend/src/layout`

En este módulo se encuentran las configuraciones de estilo y diseño de la estructura base de la app.

Se ofreceran estructuras tales como:

- Barra de navegación
- Plantilla de página
- Barra lateral
- Header / Footer
- Páginas a pantalla completa

Resulta de gran utilidad mantener estas estructuras agenas al resto de componentes para poder, de forma sencilla, visualizar las bases visuales de la app.

##### Enrutado dinámico

- Modulo usado: _React Router v6_
- Carpeta: `frontend/src/routes`

La base de la arquitectura de la app se basa en el enrutado dinámico proporcionado por _React Router v6_.

Con este módulo, se ha gestionado el enrutado de los recursos que la app ofrece, de forma que el usuario puede navegar por la aplicación, volver atrás, copiar URLs y volver a acceder a ellas a posteriori, hacer uso directo de la propia barra de navegación para acceder a ciertos recursos

Para llevar acabo este proceso se ha creado un archivo principal que gestiona las principales _routes_ de la app, correspondiendo principalmente a paginas

##### Servicios de obtención de datos

- Modulos usados: _React Query_ / _Axios_
- Carpeta: `frontend/src/services`

Los servicios ofrecidos por la API de Django son consumidos mediante la librería de peticiones http _axios_.

Esta librería está detalladamente configurada para consumir específicamente la API implementada en el backend, y, mediante interceptores anexos, permite a otros subsistemas gestionar y manipular errores, notificaciones, paginación, etc.

Además de la configuración, principalmente el uso de la librería se centra en la realización de peticiones http cualquier tipo ( GET, POST, PATCH, DELETE ... ). Para ello se ofrecen funciones que implementan peticiones concretas y que serán usadas por _react query_ para poder obtener los datos deseados.

_React query_ es una libería de gestión de peticiones mediante _hooks_, funciones que permiten configurar y modularizar el uso de peticiones y la resolución de las mismas, ofreciendo una interfaz sencilla al componente que haga uso de ellas en las que se puede encontrar: errores, estado de la petición, datos obtenidos, etc. de forma asíncrona.

Además ofrece la posibilidad de configurar facilmente funcionalidades como la paginación (y paginación infinita más concretamente) y el refresco de datos.

En los servicios implementados se listan las funciones de peticiones mediante _axios_ y se exportan los _hooks_ que hacen uso de _react query_ para ofrecer la ya mencionada interfaz a los componentes visuales.

##### Tipos de datos

- Modulos usados: _Typescript_
- Carpeta: `frontend/src/types`

_Typescript_ permite definir los tipos de datos que se usarán en la app, para facilitar la comprensión de los mismos y para prever errores.

Además, gracias al _intellisense_ y el autocompletado incrementa exponencialmente la experiencia de desarrollo, proporcionando velocidad y atajos a la hora de acceder y hacer uso de los datos.

En la app se definen tipos para los datos que se obtienen mediante la API, así como, para datos y objetos de configuración interna o relacionada con modulos y librerías de las que se hace uso.

Adicionalmente, se hace uso de tipos ya existentes y se saca gran partido al _linting_ pudiendo anticipar errores relacionados con el incorrecto uso de funciones mediante parámetros de tipos incorrectos.

##### Útiles

- Carpeta: `frontend/src/utils`

En esta carpeta se encuentran funciones útiles y reutilizables en cualquier parte de la app.

Se destacan funciones para:

- gestión y tratado de _arrays_
- mantenimiento de textos o etiquetas traducidas relacionadas a ciertos tipos
- gestión y tratado de fechas (ISO, UTC, Date ...)
- _hooks_ para aplicar _debouncing_ a ciertas funciones en casos de llamadas constantes
- gestión y tratado de _urls_ o archivos multimedia
- gestión y tratado de la paginación de datos
- tratado de valores introducidos en formularios antes de ser enviados

##### Estilo y tema

- Módulos usados: _mui_ / _tailwind_
- Carpeta: `frontend/src/styles`

El estilado de los componentes se realiza mediante el uso de librerías como _tailwind_.

Para evitar la implementación de todos los componentes más básicos, se hace uso de una libería de componentes, _mui_, que ofrece componentes reutilizables siguiendo las directivas de diseño de _Material UI_.

Para ambos módulos se mantienen ficheros de configuración donde se especifican los valores de ciertos _design tokens_, es decir, valores de espaciados, colores, tamaños, etc.

Con estos módulos se favorece la simplicidad, unicidad, cohesión y robustez del diseño de la app, permitiendo obtener una interfaz limpia, sencilla y fácil de usar.

Se destaca la forma modular y centralizada de estilado, ofreciendo un único punto de verdad, los archivos de configuración y evitando repeticiones de código y de estilos.

##### Autenticación

- Carpeta: `frontend/src/auth`

La autenticación esta gestionada mediante sesión y token en el backend.

Para iniciar sesión o registrarse, se hace uso de formularios de autenticación y de registro que mediante los _hooks_ de _react query_ envían los datos al backend y reciben el token de sesión en el frontend.

Una vez la solicitud de inicio de sesión o registro sea respondida, el proveedor de autenticación de la app añade interceptores que detectan la recepción de un token y la guardan en el _localStorage_ del navegador y se encarga de gestionarlo y proveerlo a todas las peticiones _axios_ que se hagan posteriormente.

Tanto el usuario activo como ciertos datos de sesión son guardados en el almacén de estado de la app gracias a los _hooks_ del sistema de alamacenamiento.

Además, el sistema de enrutado consultará al proveedor de autenticación para saber si el usuario está autenticado o no y ofrecer así ciertas páginas solo si existe una sesión activa.

##### Almacenamiento del estado

- Módulo usado: _react_ / _react context API_
- Carpeta: `frontend/src/store`

Las aplicaciones dinámicas prevalecen en continuo cambio y ciertos componentes son renderizados y eliminados del _dom_ frecuentemente durante la navegación por las distintas páginas y el uso de las diferentes funcionalidades.

Es por ello que se require de la posibilidad de almacenar ciertos valores en variables de estado que prevalecen y son ofrecidas a todos los componentes, sin importar la jerarquía de los mismos.

Para el almacenamiento del estado de la app, se hace uso de la API base de react, tomando los hooks _useContext_ y _useReducer_ como la base de una implementación personalizada de un almacén de estado.

Se obtiene así una implementación ligera y sencilla, libre de dependencias, legible y fácil de usar y extender.

Adicionalmente se ofreceran _hooks_ personalizados para acceder a los datos almacenados y a las funciones para añadir, modificar y eliminar los mismos.

##### Gestión de errores

Para la gestión de errores al realizar peticiones a la API, se hará uso de un componente denominado "manipulador de errores" o _errorHandler_.

Este componente, mediante interceptores de _axios_, detecta los errores y los muestra en una notificación emergente, sin importar la ruta o página en la que el usuario se encuentre.

De esta forma se unifica la gestión y visualización de errores, evitando tener que gestionarlas en componentes concretos para cada petición realizada.

Adicionalmente, se proveerá de un componente _error_ que ofrecerá funcionalidad de procesado de errores de tipo _AxiosError_, gestionando el estado, los mensajes de error y el tipo del mismo, para poder así ofrecer un mensaje relevante al usuario.

##### Gestión de notificaciones

Para la gestión de notificaciones se realiza un proceso similar al de la gestión de errores, pero con un componente denominado "Proveedor de notificaciones" o _notificationProvider_.

El componente _notificationProvider_, mediante interceptores de _axios_, detectará las notificaciones recibidas en las respuestas de las peticiones a la API y las mostrará en una notificación emergente, sin importar la ruta o página en la que el usuario se encuentre.

Adicionalmente, en la vista de notificaciones, se mostrarán todas las que se mantengan en estado además de consultar las últimas 10, para mantener la vista actualizada.

Una vez el usuario abandone la vista todas las notificaciones visualizadas serán marcadas como vistas.

Se consumirá, de forma paralela, el número de notificaciones no leídas y se mostrará en el menú de navegación, a la vez que se mantiene el valor en el almacén de estado.

#### Problemas, decisiones y soluciones

##### Almacenamiento de estado personalizado

La necesidad de almacenamiento de notificaciones y variables de sesión conllevó el estudio de la mejor solución a aplicar, se destacan:

- Redux
- Little State Machine
- Context API

Tanto _redux_ como _little state machine_ son dependencias adicionales que incluyen mucha más funcionalidad de la que se requiere.

Además, estas dependencias no facilitan el sistema de acceso a los datos y funciones diseñado, no ofrecen _hooks_ unificados y legibles.

Ante la situación anterior y queriendo obtener una solución extendible, manipulable y mantenible se opta por tomar los _hooks_ principales de la _Context API_ de _react_ (_useContext_ y _useReducer_) y añadir una implementación personalizada de un almacén
de estado.

##### Intercepción de errores y notificaciones

La configuración de axios es definida en un archivo ts estático y por tanto, una vez definida no puede modificarse o sobreescribirse desde dicho archivo.

Ante la necesidad de tomar y manipular variables del almacén de estado e interactuar con las peticiones _http_ de formas diferentes en función del estado de las mismas, (especialmente las variables de sesión), se opta por configurar los interceptores de forma dinámica.

Se mantiene por tanto un archivo de configuración de axios inicial y posteriormente en los componentes funcionales correspondientes se añaden, por cada renderizado general de la app, los interceptores de errores, notificaciones, etc.

## Modelo visual

Se ha elaborado un conjunto de _wireframes_ para maquetar el modelado visual de los objetivos principales. Sin embargo, estos diseños incluyen funcionalidades y detalles relevantes para los objetivos segundarios y adicionales.

Se sigue el principio de diseño _mobile first_, preeviendo la necesidad de ofrecer una app responsiva para todos los dispositivos y tipos de pantalla.

Puede encontrarse en [figma](https://www.figma.com/file/b1ViArNrGfaJB8vugbbbYZ/Doit-team-library?node-id=411%3A2)

### OP1 objetivos

[figma OP1](https://www.figma.com/file/b1ViArNrGfaJB8vugbbbYZ/Doit-team-library?node-id=422%3A927)

![OP1 (1)](https://user-images.githubusercontent.com/47798577/177049340-36b36e90-61e1-425a-bb07-bd42160c39e6.png)

### OP2 social

[figma OP2](https://www.figma.com/file/b1ViArNrGfaJB8vugbbbYZ/Doit-team-library?node-id=422%3A928)

![OP2](https://user-images.githubusercontent.com/47798577/177048787-f973c7ea-3161-4d10-bfeb-1b4d283af0be.png)

### OP3 plan

[figma OP3](https://www.figma.com/file/b1ViArNrGfaJB8vugbbbYZ/Doit-team-library?node-id=422%3A929)

![OP3](https://user-images.githubusercontent.com/47798577/177048817-24adb77d-5dfc-4deb-b381-d694cb6e0dec.png)
