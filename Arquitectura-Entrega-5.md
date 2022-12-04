### Descripción general de la arquitectura

La aplicación de conversión de formato de archivos de audio esta conformada por un ```API REST``` que expone los servicios relacionados con la creación y autenticación de usuarios, además de la ejecución de tareas de conversión de archivos de audio (carga, descarga, lista tareas, detalle de tarea específica). Para ejecutar las tareas de conversión, el API carga el archivo a convertir a un bucket de ```Cloud Storage```, publica un mensaje a un topic de ```Cloud Pub/Sub```, registra la tarea en una base de datos PostgreSQL de ```Cloud SQL``` y finalmente responde el request con la información de la tarea.

Para procesar la tarea de conversión, el componente ```Audio Converter (Worker)```, el cual funciona como un suscriber del tópico donde el API publica los mensajes de tareas, ejecuta los siguientes pasos: decodifica el mensaje, descarga el archivo del bucket, procesa el nuevo formato del archivo de audio utilizando la librería ```ffmpeg```, carga el archivo procesado al bucket y actualiza la fecha de procesamiento y el estado de la tarea en base de datos a ```processed```.

![entrega5-despliegue-PaaS-v1 1 drawio](https://user-images.githubusercontent.com/98719877/205494918-f626aaf0-c871-4c7e-bb0e-700b664bd792.png)

A continuación se relaciona la estrategia de despliegue de los componentes de la aplicación en los diferentes servicios GCP:

| Servicio       | Nombre       | Descripción | 
|----------------|--------------|-------------|
| Cloud Run      | web-server   | Despliega el API REST para recibir los request de las tareas de conversión. |
| Cloud Run      | worker       | Despliega el proceso de conversión de archivos de audio, ajustado como un endpoint con estrategia de entrega de mensajes Pub/Sub Push, es decir, ahora es la cola quien entrega los mensajes de las tareas de conversión. |
| Cloud SQL      | converter-db | Servicio de base de datos PostgreSQL para el almacenamiento estructurado de usuarios y tareas de conversión |
| Cloud Storage  | format-converter-4204-bucket | Servicio de almacenamiento de los archivos de audio para su respectiva carga y descarga desde las instancias web y worker |
| Cloud Pub/Sub  | audio-task   | Servicio de mensajería asíncrona de tareas de conversión entre las instancias web-server y worker |
| Compute Engine | jmeter       | Despliega JMeter para ejecutar las pruebas de carga/estrés dentro del ambiente de GCP 

### Modelo de clases

![modelo_clases](https://user-images.githubusercontent.com/98893623/197403047-9c3483bc-9117-466a-b10f-1dcfdec7d7eb.png)

### Diagrama de componentes

![image](https://user-images.githubusercontent.com/98719877/205494737-ea9890db-5004-46cc-86fe-c08ab71a2b89.png)

![image](https://user-images.githubusercontent.com/98719877/205496688-feedcb99-b7d4-4fa4-b999-b0cc3db6fa5d.png)

