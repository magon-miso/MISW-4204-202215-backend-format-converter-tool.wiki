### Descripción general de la arquitectura

La aplicación de conversión de formato de archivos de audio esta conformada por un ```API REST``` que expone los servicios relacionados con la creación y autenticación de usuarios, además de la ejecución de tareas de conversión de archivos de audio (carga, descarga, lista tareas, detalle de tarea específica). Para ejecutar las tareas de conversión, el API carga el archivo a convertir a un bucket de ```Cloud Storage```, publica un mensaje a un topic de ```Cloud Pub/Sub```, registra la tarea en una base de datos PostgreSQL de ```Cloud SQL``` y finalmente responde el request con la información de la tarea.

Para procesar la tarea de conversión, el componente ```Audio Converter (Worker)```, el cual funciona como un suscriber del tópico donde el API publica los mensajes de tareas, ejecuta los siguientes pasos: decodifica el mensaje, descarga el archivo del bucket, procesa el nuevo formato del archivo de audio utilizando la librería ```ffmpeg```, carga el archivo procesado al bucket y actualiza la fecha de procesamiento y el estado de la tarea en base de datos a ```processed```.

![entrega5-despliegue-PaaS-v1 1 drawio](https://user-images.githubusercontent.com/98719877/205494389-0dec7671-1f32-4dd4-b15d-edc6784a7926.png)


A continuación se relaciona la estrategia de despliegue de los componentes de la aplicación en los diferentes servicios GCP:

| Servicio       | Nombre       | Descripción | 
|----------------|--------------|-------------|
| Cloud Run      | web-server   | Despliega el API REST para recibir los request de las tareas de conversión. |
| Cloud Run      | worker       | Despliega el proceso de conversión de archivos de audio, ajustado como un endpoint y estrategia pub/sub push. |
| Cloud SQL      | converter-db |servicio de base de datos PostgreSQL para el almacenamiento estructurado de usuarios y tareas de conversión |
| Cloud Storage  | format-converter-4204-bucket | servicio de almacenamiento de los archivos de audio para su respectiva carga y descarga desde las instancias web y worker |
| Cloud Pub/Sub  | audio-task   | servicio de mensajería asíncrona de tareas de conversión entre las instancias web (publisher) y worker (suscriber) |
| Compute Engine | jmeter       | Despliega JMeter para ejecutar las pruebas de carga/estrés dentro del ambiente de GCP y evitar latencias de internet |

### Modelo de clases

![modelo_clases](https://user-images.githubusercontent.com/98893623/197403047-9c3483bc-9117-466a-b10f-1dcfdec7d7eb.png)

### Diagrama de componentes

![image](https://user-images.githubusercontent.com/98719877/204044983-043cd33a-dceb-4cd0-95fd-da7889e105d1.png)

![image](https://user-images.githubusercontent.com/98719877/205494737-ea9890db-5004-46cc-86fe-c08ab71a2b89.png)

