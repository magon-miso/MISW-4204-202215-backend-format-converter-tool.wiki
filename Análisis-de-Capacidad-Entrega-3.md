
## Escenario 1 - Resultados de las pruebas

<img width="517" alt="image" src="https://user-images.githubusercontent.com/98893623/201790593-3d1abd00-2f2c-4539-984b-4ec1aed47226.png">

<img width="543" alt="image" src="https://user-images.githubusercontent.com/98893623/201765782-ddddb529-266f-4f1e-8db7-96b8e7ca6d9b.png">

En las iteraciones de cada prueba hacemos 3 loops en Jmeter consecutivos cada uno de 1 minuto y de acuerdo a la cantidad descrita en la columna _Numero de iteraciones por minuto_ de la siguiente tabla. 
En la primera iteración de cada prueba las máquinas aún no han escalado, es decir solo se tiene una VM encendida en el grupo (MIG), en las siguientes iteraciones se envían las pruebas antes de que el balanceador des-escale y llegue de nuevo a una sola instancia.
La alta latencia en las primeras iteraciones de cada prueba hace que el tiempo promedio de cada prueba aumente así como el porcentaje de error.


Las hipótesis que tenemos respecto al alto porcentaje de error de las primeras iteraciones de cada prueba es que se deben a que: (1) la instancia que está encendida recibe mucho tráfico en poco tiempo y no alcanza a responder todos los requests, haciendo que algunos lleguen al time out y (2) que el balanceador de carga envía peticiones a instancias donde la aplicación aún está lista para responder.

<img width="434" alt="image" src="https://user-images.githubusercontent.com/98893623/201766658-7db3f325-1f2a-4fa3-8783-fa449abbe019.png">




## Escenario 1 - Monitoreo Recursos

### 60 threads en 60 segs, durante 3 minutos - 1 request/seg

El servidor web escala a 3 instancias desde la primera iteración, llegando al 105% de CPU de la primera instancia, sin embargo se toma cerca de 1 minuto mientras inicia las otras dos instancias y un minuto mas en tener las 3 instancias arriba, lo que se refleja en el tiempo de respuesta promedio de la primera iteración de la prueba. Durante la segunda y tercera iteración, alcanza un 30% promedio de uso de CPU por cada instancia, probablemente porque las 3 instancias ya se encontraban en ejecución.

![03-webserver-group-60-60-3-monitoring1](https://user-images.githubusercontent.com/98719877/201770190-99317a84-6cfc-4064-8d9f-49357ecbca73.png)

![03-webserver-group-60-60-3-monitoring2](https://user-images.githubusercontent.com/98719877/201770208-afaac9fc-94d1-4467-b937-a29b14d167c2.png)

### 120 threads en 60 segs, durante 3 minutos - 2 request/seg

El servidor web escala a 3 instancias desde la primera iteración, llegando al 125% de CPU de la primera instancia mientras inicias las otras dos instancias, lo que se refleja en el tiempo de respuesta promedio de la primera iteración de la prueba. Durante la segunda y tercera iteración, alcanza un 50% promedio de uso de CPU por cada instancia, muy probablemente porque las 3 instancias ya se encontraban en ejecución. La imagen evidencia una sola instancia al iniciar la primera iteración, auto-escalamiento a 3 instancias durante las 3 iteraciones y nuevamente 1 instancia al final de la prueba.

![02-webserver-group-120-60-3-monitoring1](https://user-images.githubusercontent.com/98719877/201759397-1e9d1b06-8d25-472c-8ee5-d8d3da9f36b5.png)

![02-webserver-group-120-60-3-monitoring2](https://user-images.githubusercontent.com/98719877/201759401-a5c7313a-0aa2-4df7-bc43-a557587cf1bd.png)


![webserver-escenario1-02-120-60](https://user-images.githubusercontent.com/98719877/199150844-1c46bff1-7912-42b6-9f46-0cd548438454.png)

### 180 threads en 60 segs, durante 3 minutos - 3 request/seg

El servidor web escala a 3 instancias desde la primera iteración, llegando al 100% de la CPU de cada instancia. Durante la segunda y tercera iteración de la prueba, solo alcanza un 70% promedio de uso de CPU por cada instancia, muy probablemente porque las 3 instancias ya se encontraban en ejecución. La imagen evidencia una sola instancia al iniciar la primera iteración, auto-escalamiento a 3 instancias durante las 3 iteraciones y nuevamente 1 instancia al final de las mismas.

![01-webserver-group-180-60-3-monitoring1](https://user-images.githubusercontent.com/98719877/201754464-d439c3fc-27d9-44db-b18e-b12e5835d709.png)

![01-webserver-group-180-60-3-monitoring2](https://user-images.githubusercontent.com/98719877/201759027-d512b53a-9b7b-4d70-9b17-153e5e6506ea.png)

## Escenario 2 - Resultados de las pruebas

<img width="610" alt="image" src="https://user-images.githubusercontent.com/98893623/199155151-857b8d56-fa11-4c46-89e1-5346a2007a05.png">

<img width="784" alt="image" src="https://user-images.githubusercontent.com/98893623/199154940-a4defd47-fb17-4780-a871-81e2effcc411.png">

<img width="784" alt="image" src="https://user-images.githubusercontent.com/98893623/199154872-2f12e2ec-f2ba-47e7-ba80-df85395c0fe1.png">

## Escenario 2 - Monitoreo Recursos

### 60 Threads en 60 segs - 1 request/seg: CPU se mantiene al 100% durante 2:15 mientras procesa 60 archivos, memoria estable por debajo del 20% en las 3 iteraciones.
![worker-escenario2-01-60-60](https://user-images.githubusercontent.com/98719877/199150878-5ea27139-a8b5-44ae-8530-a8c8d5d80b3a.png)

### 120 Threads en 60 segs - 1 request/seg: CPU se mantiene al 100% durante 5:25 mientras procesa 120 archivos, memoria estable por debajo del 20% en las 3 iteraciones. 
![worker-escenario2-02-120-60](https://user-images.githubusercontent.com/98719877/199150954-7f46d3ce-7ceb-436f-9948-e8b24f7d5d99.png)

### 180 Threads en 60 segs - 1 request/seg: CPU se mantiene al 100% durante 8:37 mientras procesa 180 archivos, memoria estable entre 22% y 24% en las 3 iteraciones.
![worker-escenario2-03-180-60](https://user-images.githubusercontent.com/98719877/199150969-96aa583c-8f28-4565-8484-16976d4d0a64.png)

### 240 Threads en 60 segs - 1 request/seg: CPU se mantiene al 100% durante 12:07 mientras procesa 240 archivos, memoria estable entre 22% y 24% en las 3 iteraciones
![worker-escenario2-04-240-60](https://user-images.githubusercontent.com/98719877/199150984-a6a34eac-a908-4958-8827-70f71b2342e9.png)


## Comparación de los resultados
Al validar las pruebas de carga se evidencia que para esta tercera entrega con implementación de auto escalabilidad de la capa web en la nube utilizando balanceador de carga y un grupo de instancias adminsitrado, los requests por minuto disminuyeron aproximadamente de 360 RPM a 120 RPM y la cantidad de archivos procesados antes de 10 minutos disminuyeron de 22 a 16.

Consideramos que lo anterior se puede deber a:

* El despliegue y ejecución de las pruebas en esta ocasión se realizó sobre máquinas virtuales con S.O. Debian, a diferencia de la implementación local que se realizó desde contenedores con S.O. Alpine, el cual es mucho más liviano.

* Se añadió tiempo de latencia a la carga de imágenes desde el API dado que la implementación de buckets de Cloud Storage adicionó 400ms de upload/download apróximadamente.


## Consideraciones necesarias para escalar las aplicaciones para que soporte miles de usuarios

Con el objetivo de que la aplicación soporte una gran cantidad de usuarios, el equipo identifica los siguientes puntos que pueden ser claves para cumplir esta meta y deberían ser evaluados en futuras implementaciones:

* El uso de contenedores facilitaría el despliegue de las aplicaciones, su portabilidad y su escalamiento horizontal. Esto permitiría manejar de manera más eficiente los recursos y adicionalmente disminuir el tiempo de de arranque de las instancias del grupo administrado para el auto-escalamiento.

* Separar del API la carga del archivo al bucket a una tarea asíncrona, aprovechando la cola Redis, con el objetivo de disminuir el tiempo de respuesta promedio.

* En el componente asíncrono encargado de las tareas de conversión, el uso de más hilos de ejecución permitiría mayor cantidad de archivos procesados en paralelo.

* El cambio del método pub/sub a una cola de mensajes, permitiría lograr el escalamiento horizontal que queremos implementar con los contenedores, evitando multi procesamiento de un mismo archivo.

* El uso de sistemas operativos livianos como Alpine permitirían tener contenedores mas eficientes y rápidos.

## Limitaciones del despliegue

Las limitaciones que evidenció el equipo y que son puntos de mejora para siguientes implementaciones son las siguientes:

* La librería ffmpeg que soporta la conversión de archivos presentó comportamientos erróneos durante el procesamiento de algunos de éstos, comportamiento que no se evidenció en el despliegue de la primera entrega en contenedores con sistema operativo Alpine, a pesar que se trataba de la misma lista de audios.

* El no manejo de las excepciones por parte del proceso worker impactó algunas pruebas deteniendo el procesamiento y el servicio en si mismo.

* El uso de máquinas virtuales agregó complejidad al despliegue, ya que para correr las aplicaciones había que instalar todas las dependencias necesarias para ejecutarla correctamente y si se creaba una nueva máquina virtual se debía repetir el mismo proceso. Además, los procesos de inicio de un sistema operativo como Debian aumenta el tiempo de encendido de la aplicación, esto no permite atender las peticiones en el momento que se requiere, sobrecargando una instancia y generando errores.