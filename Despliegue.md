## Entornos e Instancias

El proyecto ha sido dockerizado desde su inicio buscando que el CI/CD sea sencillo, extendible y eficiente.

### Local

En un entorno local, se puede desplegar el proyecto tanto manualmente, instanciando Mongo como un servicio y ejecutando el proyecto django mediante el comando `./manage.py runserver` habiendose construido el frontend previamente con `npm install && npm run build`.

Adicionalmente, puede ejecutarse la aplicación completa mediante la configuración de docker-compose local. Para ello basta con construir la imagen de la aplicación con `docker build .` y posteriormente correr `docker-compose up`.

Los archivos locales son: [Dockerfile](https://github.com/P2JN/doit/blob/main/Dockerfile) y [docker-compose.yml](https://github.com/P2JN/doit/blob/main/docker-compose.yml)


### Producción y Test

Mediante pipelines de release se construyen y publican en un registro privado en github (github container registry) las imagenes de los contenedores correspondientes a la rama de desarrollo (development) y la rama de producción (main).

Adicionalmente, se ha construido manualmente y subido al registro privado una imagen de mongo para evitar dependencias con registros externos y agilizar el despliegue en Azure.

Posteriormente, en Azure, se mantinen dos aplicaciones diferentes en las que mediante un archivo de configuración de composición concreto para azure, se despliegan contenedores de la base de datos y la aplicación que se obtienen del registro privado de la organización en github. 

Archivo de configuración en azure: [azure-compose.yml](https://github.com/P2JN/doit/blob/main/azure-compose.yml)


## Enlaces

- local: http://localhost:8000 o http://localhost
- test: https://doit-test.azurewebsites.net/
- prod: https://doit-app.azurewebsites.net/

