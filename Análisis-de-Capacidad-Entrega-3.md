
## Escenario 1 - Resultados de las pruebas
<img width="494" alt="image" src="https://user-images.githubusercontent.com/98893623/203195343-c8ae5e9a-ab50-4e9c-ad64-65f0cd0e16ce.png">
<img width="495" alt="image" src="https://user-images.githubusercontent.com/98893623/203195447-efe33722-acd1-41c3-81a0-10b12fc42d66.png">


EDITAR:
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


### 180 threads en 60 segs, durante 3 minutos - 3 request/seg

El servidor web escala a 3 instancias desde la primera iteración, llegando al 100% de la CPU de cada instancia. Durante la segunda y tercera iteración de la prueba, solo alcanza un 70% promedio de uso de CPU por cada instancia, muy probablemente porque las 3 instancias ya se encontraban en ejecución. La imagen evidencia una sola instancia al iniciar la primera iteración, auto-escalamiento a 3 instancias durante las 3 iteraciones y nuevamente 1 instancia al final de las mismas.

![01-webserver-group-180-60-3-monitoring1](https://user-images.githubusercontent.com/98719877/201754464-d439c3fc-27d9-44db-b18e-b12e5835d709.png)

![01-webserver-group-180-60-3-monitoring2](https://user-images.githubusercontent.com/98719877/201759027-d512b53a-9b7b-4d70-9b17-153e5e6506ea.png)


## Escenario 2 - Resultados de las pruebas

<img width="613" alt="image" src="https://user-images.githubusercontent.com/98893623/201798464-da465f9f-d0c6-4a84-8ca8-b8d94ae77bce.png">

<img width="582" alt="image" src="https://user-images.githubusercontent.com/98893623/201798529-81870d05-84ce-4e3d-9bfe-8b9a0acd9aa6.png">



## Escenario 2 - Monitoreo Recursos

### 60 Threads en 60 segs - 1 request/seg: 

CPU presenta consumo inferior al 100% (Aproximadamente 80% de utilización) durante 3:18 min. mientras procesa 60 archivos, en cuanto a consumo de memoria se observa una utilización aproximada del 21% o 22% en la iteración.

![04-worker-60-60-1-monitoring](https://user-images.githubusercontent.com/98719877/201797324-b4c72df1-ec43-4674-aa4c-2093567b1dc1.png)

### 120 Threads en 60 segs - 1 request/seg: 

CPU continua con una utilización inferior al 100% durante 7:27 min. mientras procesa 120 archivos, memoria estable, se observa un pico que no supera el 25% manteniéndose por encima del 22% en la iteración. 

![05-worker-120-60-1-monitoring](https://user-images.githubusercontent.com/98719877/201797339-03cbbca2-a026-4ee3-a87a-d089c55dde08.png)

### 150 Threads en 60 segs - 1 request/seg: 

CPU continua su utilización por debajo del 100% durante 9:35 min. mientras procesa 150 archivos, memoria estable entre 22% en la iteración.

![06-worker-150-60-1-monitoring](https://user-images.githubusercontent.com/98719877/201798919-9b0cc31e-fd23-4d9e-ab65-1381a0a9bd52.png)

### 180 Threads en 60 segs - 1 request/seg: 

CPU se mantiene por debajo del 100% durante 11:41 min. mientras procesa 180 archivos, memoria estable entre 23% en la iteración.

![07-worker-180-60-1-monitoring](https://user-images.githubusercontent.com/98719877/201797284-9260eef8-28ea-4d98-9685-78c6e44d5914.png)

## Evidencia de carga de archivos:
![11-bucket](https://user-images.githubusercontent.com/98719877/201798999-849560c4-0288-43a7-9e5d-4f5869bd32f2.png)

## Comparación de los resultados
Al validar las pruebas de carga se evidencia que para esta tercera entrega con implementación de auto escalabilidad de la capa web en la nube utilizando balanceador de carga y un grupo de instancias adminsitrado, los requests por minuto disminuyeron aproximadamente de 360 RPM a 120 RPM y la cantidad de archivos procesados antes de 10 minutos disminuyeron de 22 a 16.

Consideramos que lo anterior se puede deber a:

* El despliegue y ejecución de las pruebas en esta ocasión se realizó sobre máquinas virtuales con S.O. Debian, a diferencia de la implementación local que se realizó desde contenedores con S.O. Alpine, el cual es mucho más liviano.

* Se añadió tiempo de latencia a la carga de imágenes desde el API dado que la implementación de buckets de Cloud Storage adicionó 400ms de upload/download apróximadamente.


## Consideraciones necesarias para escalar las aplicaciones para que soporte miles de usuarios

Con el objetivo de que la aplicación soporte una gran cantidad de usuarios, el equipo identifica los siguientes puntos que pueden ser claves para cumplir esta meta y deberían ser evaluados en futuras implementaciones:

* El uso de contenedores facilitaría el despliegue de las aplicaciones, su portabilidad y su escalamiento horizontal. Esto permitiría manejar de manera más eficiente los recursos y adicionalmente disminuir el tiempo de de arranque de las instancias del grupo administrado para el auto-escalamiento.

* En caso de ser necesario continuar implementando instancias Compute Engine, se recomienda la creación de instancias compute-optimized de la serie C2, esto tanto para el web server como para el worker.

* Separar del API la carga del archivo al bucket a una tarea asíncrona, aprovechando la cola Redis, con el objetivo de disminuir el tiempo de respuesta promedio.

* En el componente asíncrono encargado de las tareas de conversión, el uso de multi-threading permitiría mayor cantidad de archivos procesados en paralelo, aprovechando las vCPUs de la instancia.

* El cambio del método pub/sub a una cola de mensajes, permitiría lograr el escalamiento horizontal que queremos implementar con los contenedores, evitando multi procesamiento de un mismo archivo.

* El uso de sistemas operativos livianos como Alpine permitirían tener contenedores mas eficientes y rápidos.

## Limitaciones del despliegue

Las limitaciones que evidenció el equipo y que son puntos de mejora para siguientes implementaciones son las siguientes:

* La librería ffmpeg que soporta la conversión de archivos presentó comportamientos erróneos durante el procesamiento de algunos de éstos, comportamiento que no se evidenció en el despliegue de la primera entrega en contenedores con sistema operativo Alpine, a pesar que se trataba de la misma lista de audios.

* El no manejo de las excepciones por parte del proceso worker impactó algunas pruebas deteniendo el procesamiento y el servicio en si mismo.

* El uso de máquinas virtuales agregó complejidad al despliegue, ya que para correr las aplicaciones había que instalar todas las dependencias necesarias para ejecutarla correctamente y si se creaba una nueva máquina virtual se debía repetir el mismo proceso. Además, los procesos de inicio de un sistema operativo como Debian aumenta el tiempo de encendido de la aplicación, esto no permite atender las peticiones en el momento que se requiere, sobrecargando una instancia y generando errores.