### Descripción general de la arquitectura

Como arquitectura de la aplicación se tiene un API REST que recibe las solicitudes desde un cliente, que en este caso de pruebas será JMeter. El API REST se encarga de la autenticación de usuarios y de ejecutar las solicitudes no relacionadas a la conversión de los archivos. 

Las solicitudes relacionadas a tareas para conversión de archivos se persisten en la base de datos usando un motor de Postgres y su ejecución se encola usando una táctica de pubsub con el broker de mensajería Redis, para luego ser recibidas por el componente _Audio Converter_ que se encarga del proceso de conversión.

Existe un componente _Monitor_ creado para medir el estado de los recursos de la máquina sobre la que están corriendo. 

El despliegue de los componentes se hace usando contenedores de Docker, teniendo los siguientes contenedores:
* **web-converter:** Contiene la API REST y el componente de conversión
* **db-converter:** Contiene la base de datos de Postgres
* **redis-converter:** Contiene la instancia de Redis
* **tester:** Contiene la instancia de JMeter que ejecuta las pruebas de carga/estrés.



### Modelo de contexto
![modelo_contexto](https://user-images.githubusercontent.com/98893623/197401931-3a805237-3225-4666-b7db-acfad1b1ec1c.png)

### Modelo de clases

![modelo_clases](https://user-images.githubusercontent.com/98893623/197403047-9c3483bc-9117-466a-b10f-1dcfdec7d7eb.png)


### Modelo de componentes

![modelo_componentes](https://user-images.githubusercontent.com/98893623/197419548-c644a853-04fa-4ce6-8cce-bb6affb6110a.png)


### Modelo de despliegue


![modelo_despliegue](https://user-images.githubusercontent.com/98893623/197419626-18a69989-90d8-47d4-8ffd-5fd4590e0d0c.png)

