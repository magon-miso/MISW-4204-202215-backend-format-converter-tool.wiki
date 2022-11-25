### Descripción general de la arquitectura

La aplicación de conversión de formato de archivos de audio esta conformada por un ```API REST``` que expone los servicios relacionados con la creación y autenticación de usuarios, además de la ejecución de tareas de conversión de archivos de audio (carga, descarga, lista tareas, detalle de tarea específica). Para ejecutar las tareas de conversión, el API carga el archivo a convertir a un bucket de ```Cloud Storage```, publica un mensaje a un topic de ```Cloud Pub/Sub```, registra la tarea en una base de datos PostgreSQL de ```Cloud SQL``` y finalmente responde el request con la información de la tarea.

Para procesar la tarea de conversión, el componente ```Audio Converter (Worker)```, el cual funciona como un suscriber del tópico donde el API publica los mensajes de tareas, ejecuta los siguientes pasos: decodifica el mensaje, descarga el archivo del bucket, procesa el nuevo formato del archivo de audio utilizando la librería ```ffmpeg```, carga el archivo procesado al bucket y actualiza el estado de la tarea en base de datos a ```processed```.

![entrega4-escalamiento-backend-v1 1](https://user-images.githubusercontent.com/98719877/202824018-1b0c830d-99a5-4ed2-afce-c5aba7f40967.png)

El despliegue de los componentes de la aplicación se implementa en App Engine:

| App Engine | Descripción | 
|------------|-------------|
| web-server | Despliega el API REST para recibir los request de las tareas de conversión. |
| worker     | Despliega el proceso de conversión de archivos de audio. |

Para la integración de los componentes de la aplicación se utilizan los siguientes servicios GCP:

| Servicio      | Descripción | 
|---------------|-------------|
| Cloud SQL     | servicio de base de datos PostgreSQL para el almacenamiento estructurado de usuarios y tareas de conversión |
| Cloud Storage | servicio de almacenamiento de los archivos de audio para su respectiva carga y descarga desde las instancias web y worker |
| Cloud Pub/Sub | servicio de mensajería asíncrona de tareas de conversión entre las instancias web (publisher) y worker (suscriber) |

| Instance | Descripción | 
|----------|-------------|
| jmeter   | Despliega JMeter para ejecutar las pruebas de carga/estrés dentro del ambiente de GCP y evitar latencias de internet |

### Modelo de contexto

![Contexto](https://user-images.githubusercontent.com/99229818/198921893-8cc96dcb-1faf-4d7f-97ed-7d2905810e9c.PNG)

### Modelo de clases

![modelo_clases](https://user-images.githubusercontent.com/98893623/197403047-9c3483bc-9117-466a-b10f-1dcfdec7d7eb.png)

### Diagrama de componentes

![image](https://user-images.githubusercontent.com/98719877/202820328-e7116ab1-0d44-4295-a414-96e7e1392b68.png)
