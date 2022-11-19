### Descripción general de la arquitectura

La aplicación de conversión de formato de archivos de audio esta conformada por un ```API REST``` que expone los servicios relacionados con la creación y autenticación de usuarios, además de la ejecución de tareas de conversión de archivos de audio (carga, descarga, lista tareas, detalle de tarea específica). Para ejecutar las tareas de conversión, el API carga el archivo a convertir a un bucket de ```Cloud Storage```, publica un mensaje a un topic de ```Cloud Pub/Sub```, registra la tarea en una base de datos PostgreSQL de ```Cloud SQL``` y finalmente responde el request con la información de la tarea.

Para procesar la tarea de conversión, el componente ```Audio Converter / Worker```, el cual es un suscriber del tópico donde el API publica los mensajes de tareas, ejecuta los siguientes pasos: decodifica el mensaje, descarga el archivo del bucket, procesa el nuevo formato del archivo de audio utilizando la librería ```ffmpeg```, carga el archivo procesado al bucket y actualiza el estado de la tarea en base de datos a ```processed```.

El despliegue de los componentes se implementa en instancias de Compute Engine, cada una con una tarea específica:

| Instancia  | Descripción | 
|------------|-------------|
| web-server | Despliega el API REST para recibir los request de las tareas de conversión. Se implementa un managed instance group para el auto escalamiento basado en % de uso de la CPU |
| worker     | Despliega el proceso de conversión de archivos de audio. Se implementa un managed instance group para el auto escalamiento basado en % de uso de la CPU  |
| jmeter     | Despliega JMeter para ejecutar las pruebas de carga/estrés dentro del ambiente de GCP y evitar latencias de internet |

Para la integración de los compoenentes de la solución utilizan los siguientes GCP Managed Services:

| Servicio      | Descripción | 
|---------------|-------------|
| MIG           | servicio para auto-escalar las instancias del web-server y del worker, en alta disponibilidad (multi-zona), basado en políticas de uso de CPU |
| Load Balancer | servicio para balancear cargas entre las instancias del web-server auto-escaladas |
| Cloud SQL     | servicio de base de datos PostgreSQL para el almacenamiento estructurado de usuarios y tareas de conversión |
| Cloud Storage | servicio de almacenamiento de los archivos de audio para su respectiva carga y descarga desde las instancias web y worker |
| Cloud Pub/Sub | servicio de mensajería asíncrona de tareas de conversión entre las instancias web (publisher) y worker (suscriber) |

### Modelo de contexto

![Contexto](https://user-images.githubusercontent.com/99229818/198921893-8cc96dcb-1faf-4d7f-97ed-7d2905810e9c.PNG)

### Modelo de clases

![modelo_clases](https://user-images.githubusercontent.com/98893623/197403047-9c3483bc-9117-466a-b10f-1dcfdec7d7eb.png)

### Diagrama de componentes

![image](https://user-images.githubusercontent.com/98719877/202820328-e7116ab1-0d44-4295-a414-96e7e1392b68.png)

### Diagrama de despliegue

![entrega4-escalamiento-backend-v1 1](https://user-images.githubusercontent.com/98719877/202824018-1b0c830d-99a5-4ed2-afce-c5aba7f40967.png)
