### Análisis de Capacidad

Como arquitectura de la aplicación se tiene un API REST que recibe las solicitudes desde un cliente, que en este caso de pruebas será JMeter. El API REST se encarga de la autenticación de usuarios y de ejecutar las solicitudes no relacionadas a la conversión de los archivos. 

El despliegue de los componentes se hace usando contenedores de Docker, teniendo los siguientes contenedores:
* **web-converter:** Contiene la API REST y el componente de conversión
* **db-converter:** Contiene la base de datos de Postgres

### Escenario 1
![modelo_contexto](https://user-images.githubusercontent.com/98893623/197401931-3a805237-3225-4666-b7db-acfad1b1ec1c.png)


### Escenario 2
![modelo_contexto](https://user-images.githubusercontent.com/98893623/197401931-3a805237-3225-4666-b7db-acfad1b1ec1c.png)
