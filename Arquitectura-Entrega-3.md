### Descripción general de la arquitectura
Como arquitectura de la aplicación se tiene un API REST que recibe las solicitudes desde un cliente, que en este caso de pruebas será JMeter. El API REST se encarga de la autenticación de usuarios y de ejecutar las solicitudes no relacionadas a la conversión de los archivos.

Las solicitudes relacionadas a tareas para conversión de archivos se persisten en la base de datos usando una instancia de Google Cloud SQL Postgres y su ejecución se encola usando una táctica de pubsub con el broker de mensajería Redis, para luego ser recibidas por el componente Audio Converter que se encarga del proceso de conversión.

El despliegue de los componentes se hace usando instancias de Compute Engine, cada una con una tarea específica:

| Instance        | Descripción | 
|-----------------|-------------|
| web-converter   | Instancia del API REST que se utiliza como template para el grupo de instancias que implementa el auto escalamiento |
| redis-converter | Instancia Redis que se utiliza como message broker de tareas de conversión entre el API y el worker |
| worker          | Instancia que ejecuta el procesamiento de conversión de archivos de audio solicitados por el API  através de Redis |
| jmeter          | Instancia JMeter para ejecutar las pruebas de carga/estrés directamente dentro del ambiente de GCP |

Adicionalmente, la solución utiliza los siguientes servicios GCP:

| Servicio       | Descripción | 
|----------------|-------------|
| Load Balancer  | permite auto escalar el API Rest, utilizando el template del web-converter, basado en políticas de uso de CPU |
| Cloud SQL      | base de datos PostgreSQL para el almacenamiento estructurado de usuarios y taDescripción reas de conversión |
| Cloud Storage  | almacenamiento de los archivos de audio para poder ser compartidos entre las instancias web y el worker |


### Modelo de contexto

![Contexto](https://user-images.githubusercontent.com/99229818/198921893-8cc96dcb-1faf-4d7f-97ed-7d2905810e9c.PNG)

### Modelo de clases

![modelo_clases](https://user-images.githubusercontent.com/98893623/197403047-9c3483bc-9117-466a-b10f-1dcfdec7d7eb.png)

### Diagrama de componentes

![Componentes](https://user-images.githubusercontent.com/98719877/201739448-ad18d357-361a-4ccf-88b4-e915e961fa21.png)


### Diagrama de despliegue

![Despliegue](https://user-images.githubusercontent.com/98719877/201708852-343b048f-cc2a-4b42-b2ba-232c6361c879.png)


