## Escenario 1 - Resultados de las pruebas

Para cada prueba realizamos 3 iteraciones con el fin de tener datos que tengan una mayor validez, como se observa en la tabla de resultados de iteración por prueba. 

En cada prueba realizada iniciamos en 60 requests por minuto, sin embargo inmediatamente observamos que el promedio de respuesta superaba de manera importante la métrica de 1500 ms, por lo que tomamos la decisión de ir decreciendo en 15 requests por minuto para tratar de encontrar xxx.

Respecto a las pruebas anteriores observamos una mejora importante en la cantidad máxima de requests por minuto antes de llegar a los 1500 ms, que es analizada en el apartado final del documento. Así mismo se presentó un porcentaje de error inferior, con errores solo en 2 iteraciones.


<img width="515" alt="image" src="https://user-images.githubusercontent.com/98893623/203196032-01da3f3d-7d01-46b8-a93b-ce5782986890.png">

<img width="495" alt="image" src="https://user-images.githubusercontent.com/98893623/203195882-609522f6-516b-4057-9592-34f29cc602b9.png">

<img width="497" alt="image" src="https://user-images.githubusercontent.com/98893623/203195939-7f7ecfd5-1a23-4b76-9660-9f863df3abd3.png">


## Escenario 1 - Monitoreo Recursos

Para las 3 iteraciones se evidencia que la utilización de la CPU no supera el 10%, con excepción del pico cercano al 20% ocasionado por el vencimiento del token durante la tercera iteración de la prueba de 45 RPM. 

Con respecto a la utilización de la memoria, esta permanece estable por debajo del 50%, con excepción de la caida al 25% ocasionada por el vencimiento del token durante la tercera iteración de la prueba de 45 RPM. 

![entrega5-webserver-01](https://user-images.githubusercontent.com/98719877/205520186-36b1e6a8-c923-405f-92a8-818b7b5ea490.png)


## Escenario 2 - Resultados de las pruebas

El mayor impacto de esta cuarta entrega se evidencia en el procesamiento asíncrono de archivos. Al compararlo con la entrega anterior se llegan a procesar hasta 5 veces más archivos por minuto, convirtiendo archivos en menos de 1 segundo en promedio en los mejores escenarios. 

Sin embargo, el proceso de conversión dentro de las instancias se convirtió en un impedimento para seguir escalando, dado que era terminado en medio del procesamiento, dejando así archivos sin convertir.

Las consideraciones y análisis de este comportamiento se encuentra en los apartados finales de este documento.

<img width="610" alt="image" src="https://user-images.githubusercontent.com/98893623/203196642-45e437a6-3d8b-4637-8a5e-ff97a75e88fd.png">
<img width="740" alt="image" src="https://user-images.githubusercontent.com/98893623/203196878-41fcbc55-a566-41cf-a947-69b4ffa6bb26.png">
<img width="592" alt="image" src="https://user-images.githubusercontent.com/98893623/203197571-03fa9e83-e618-4512-b81a-76c1d3cce7a0.png">


## Escenario 2 - Monitoreo Recursos

Al igual que las pruebas del primer escenario, se evidencia que la utilización de la CPU tampoco supera el 10% y con respecto a la utilización de la memoria, esta se encuentra estable por debajo del 50%. 

![entrega5-worker-01](https://user-images.githubusercontent.com/98719877/205520623-c976bc4c-e49c-4d3c-aacf-8c3c1adcb425.png)

## Evidencia uso servicios GCP

### Mensajes Pub/Sub:

![entrega5-pubsub-01](https://user-images.githubusercontent.com/98719877/205520569-77656a73-435e-468e-8377-390cbdf3886b.png)

### Carga de archivos Cloud Storage:

![entrega5-storage-01](https://user-images.githubusercontent.com/98719877/205520582-8ba16b39-f2f0-4ab0-8ad6-ff564a74d40a.png)

### Cloud SQL:

No se evidencia ningún impacto en la CPU con los niveles de carga de las pruebas en los dos escenarios.

![entrega5-sql-01](https://user-images.githubusercontent.com/98719877/205520600-ef15b18b-b44a-4ae0-a673-bfba7ef6a298.png)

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

