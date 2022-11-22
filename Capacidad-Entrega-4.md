
## Escenario 1 - Resultados de las pruebas

Para cada prueba realizamos 3 iteraciones con el fin de tener datos que tengan una mayor validez, como se observa en la tabla de resultados de iteración por prueba. 

En cada prueba realizada aumentamos 60 requests por minuto de forma lineal, observamos que la velocidad de respuesta se mantiene de forma estable hasta 360 requests por minuto, luego de esto crece de forma no lineal cuando se pasa a 420 y 480 requests por minuto.

Respecto a las pruebas anteriores observamos una mejora importante en la cantidad máxima de requests por minuto antes de llegar a los 1500 ms, que es analizada en el apartado final del documento. Así mismo se presentó un porcentaje de error inferior, con errores solo en 2 iteraciones.


<img width="515" alt="image" src="https://user-images.githubusercontent.com/98893623/203196032-01da3f3d-7d01-46b8-a93b-ce5782986890.png">

<img width="495" alt="image" src="https://user-images.githubusercontent.com/98893623/203195882-609522f6-516b-4057-9592-34f29cc602b9.png">

<img width="497" alt="image" src="https://user-images.githubusercontent.com/98893623/203195939-7f7ecfd5-1a23-4b76-9660-9f863df3abd3.png">




## Escenario 1 - Monitoreo Recursos

### Autoescalamiento

Desde la primera prueba con 60 RPM de la primera iteración se activa el auto escalamiento de las 3 instancias del web server. En la segunda y tercera iteración se evidencia un máximo de 4 instancias, sin embargo esto se explica porque en ese preciso instante el seb server estaba desescalando y volvió a escalar para mantener las 3 instacias.

![entreg4-web-server-01](https://user-images.githubusercontent.com/98719877/203198450-944c043f-a1c3-4198-a375-e4b0edb521ce.png)

### CPU 

Para las 3 iteraciones se evidencia que durante las pruebas de 480 RPM, la utilización de la CPU supera la capacidad, lo cual es coherente con el resultado de request promedio superior a 1500 ms.

![entreg4-web-server-02](https://user-images.githubusercontent.com/98719877/203198457-566afe21-9bee-4caf-be01-a49e97b2b65c.png)

### I/O, Network

![entreg4-web-server-03](https://user-images.githubusercontent.com/98719877/203198471-766653b6-1014-410c-98dc-118fbccf2692.png)

## Escenario 2 - Resultados de las pruebas

El mayor impacto de esta cuarta entrega se evidencia en el procesamiento asíncrono de archivos. Al compararlo con la entrega anterior se llegan a procesar hasta 5 veces más archivos por minuto, convirtiendo archivos en menos de 1 segundo en promedio en los mejores escenarios. 

Sin embargo, el proceso de conversión dentro de las instancias se convirtió en un impedimento para seguir escalando, dado que era terminado en medio del procesamiento, dejando así archivos sin convertir.

Las consideraciones y análisis de este comportamiento se encuentra en los apartados finales de este documento.

<img width="610" alt="image" src="https://user-images.githubusercontent.com/98893623/203196642-45e437a6-3d8b-4637-8a5e-ff97a75e88fd.png">
<img width="740" alt="image" src="https://user-images.githubusercontent.com/98893623/203196878-41fcbc55-a566-41cf-a947-69b4ffa6bb26.png">
<img width="592" alt="image" src="https://user-images.githubusercontent.com/98893623/203197571-03fa9e83-e618-4512-b81a-76c1d3cce7a0.png">


## Escenario 2 - Monitoreo Recursos

### Autoescalamiento

A pesar que al final de las pruebas de cada iteración el proceso python se auto detiene por el desbordamiento de mensajes a procesar, se evidencia que las instancias no desescalan.

![entreg4-worker-01](https://user-images.githubusercontent.com/98719877/203198654-e760c058-a647-4f13-829b-8476d784b716.png)

### CPU

Para las dos iteraciones ejecutadas en el segundo escenario, se evidencia que la utilización de CPU alcanza a superar la capacidad de CPU en un factor de 3 a 4 veces, muy probablemente por la ejecución en paralelo de la función asíncrona que procesa el mensaje de la tarea de conversión de archivos de audio.

![entreg4-worker-02](https://user-images.githubusercontent.com/98719877/203198665-91b1d015-05ca-44fd-a21c-9ccd74589a30.png)

### I/O, Network

![entreg4-worker-03](https://user-images.githubusercontent.com/98719877/203198674-098e6c59-77bd-4c61-901c-8fc989c5eb3e.png)

## Evidencia uso servicios GCP

### Mensajes Pub/Sub:

![entreg4-pubsub](https://user-images.githubusercontent.com/98719877/203198953-52a3ad27-f03c-4e1c-8e22-4192c320680d.png)

### Carga de archivos Cloud Storage:

![entreg4-storage](https://user-images.githubusercontent.com/98719877/203198733-49e5f492-2442-41a6-90bd-c41a3ea870b5.png)

### Cloud SQL:

No se evidencia ningún impacto en la CPU con los niveles de carga de las pruebas en los dos escenarios.

![entreg4-cloud-sql](https://user-images.githubusercontent.com/98719877/203198868-856e53a3-92bb-4df2-bbd3-66a69283debf.png)


## Comparación de los resultados

Al validar las pruebas de carga de la cuarta entrega se evidencia que al implementar Cloud Pub/Sub en conjunto con auto scaling del backend con grupo de instancias administrado en GCP, los requests por minuto procesados en menos de 1500 ms aumentaron aproximadamente de 120 RPM a 420 RPM y la cantidad de archivos procesados antes de 10 min aumentaron de 16 a un promedio de 74. Sobre esto último es importante mencionar que se alcanzó a superar la métrica de los 10 minutos, solo se llegó hasta 3:32 min, debido a que el worker no tiene la capacidad de procesar una mayor cantidad de mensajes de la cola Pub/Sub, lo que causaba que el proceso python terminase abruptamente.

Consideramos que lo anterior puede estar relacionado a las siguientes causas:

* Configuración del grupo de instancias administradas del web server en alta disponibilidad.

* Cambio del broker Redis en una instancia de Compute Engine al servicio de mensajería asíncrona autoadministrado de GCP (Pub/Sub).

* Implementación en el worker de la función asíncrona para el procesamiento del mensaje por parte del suscriber del tópico Pub/Sub, brindando capacidad de procesamiento en paralelo.

* No se logró implementar un health-check para el grupo de instancias administradas del worker, de tal manera que cuando el proceso python se detenía abruptamente por el desbordamiento de mensajes, nunca se reemplazaron las instancias unhealth.


## Consideraciones necesarias para escalar las aplicaciones para que soporte miles de usuarios

Con el objetivo de que la aplicación soporte una gran cantidad de usuarios, el equipo identifica los siguientes puntos que pueden ser claves para cumplir esta meta y deberían ser evaluados en futuras implementaciones:

* Utilizar instancias compute-optimized para el worker.

* Utilizar sistemas operativos livianos como Alpine permitirían tener contenedores mas eficientes y rápidos de iniciar.

* Implementar el health-check del grupo de instancias administradas del worker.

* Aumentar el límite máximo del grupo de instancias administradas tanto para el web-server como para el worker.

* Optimizar el tiempo promedio del request separando a una tarea asincrona la carga del archivo original en Cloud Storage y una vez esté cargado se envíe el mensaje a la cola para ser procesado por el(los) worker(s).


## Limitaciones del despliegue

Las limitaciones que evidenció el equipo y que son puntos de mejora para siguientes implementaciones son las siguientes:

* La librería ffmpeg que soporta la conversión de archivos presentó comportamientos erróneos durante el procesamiento de algunos de éstos, comportamiento que no se evidenció en el despliegue de la primera entrega en contenedores con sistema operativo Alpine, a pesar que se trataba de la misma lista de audios.

* El no manejo de las excepciones por parte del proceso worker impactó algunas pruebas deteniendo el procesamiento y el servicio en si mismo.

* El proceso de inicio del sistema operativo Debian aumentó el tiempo de encendido de las instancias durante el auto escalamiento.

* Dificultad en la implementación y configuración del suscriber Pub/Sub (timeouts, message ack, database context, flow control).

* Imposibilidad de implementar el health-check para el grupo de instancias administradas del worker, dado que la configuración del mismo utiliza parámetros como protocolos y puertos, sin embargo para el worker se requería conocer el estado del proceso python en ejecución.

