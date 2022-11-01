

## Escenario 1 - Resultados de las pruebas

<img width="521" alt="image" src="https://user-images.githubusercontent.com/98893623/199155116-1eff634c-d860-49ea-b9c0-05b158e74cf6.png">

<img width="658" alt="image" src="https://user-images.githubusercontent.com/98893623/199155025-1bff7db3-a7d5-436d-b13d-3ed2dbf98dc1.png">

<img width="496" alt="image" src="https://user-images.githubusercontent.com/98893623/199154811-8332fefc-a4c5-4e63-9fc0-743a23e3a63e.png">

## Escenario 1 - Monitoreo Recursos

### 60 Threads en 60 segs - 1 request/seg: CPU se mantiene por debajo del 20%, memoria estable entre 22% y 24% en las 3 iteraciones.
![webserver-escenario1-01-60-60](https://user-images.githubusercontent.com/98719877/199150829-bcb439ae-8cac-4514-8baa-aa035e17678e.png)

### 120 Threads en 60 segs - 1 request/seg: CPU oscila entre el 30% y 40%, memoria estable entre 22% y 24% en las 3 iteraciones. 
![webserver-escenario1-02-120-60](https://user-images.githubusercontent.com/98719877/199150844-1c46bff1-7912-42b6-9f46-0cd548438454.png)

### 180 Threads en 60 segs - 1 request/seg: CPU oscila entre el 40% y 60%, memoria estable entre 22% y 24% en las 3 iteraciones.
![webserver-escenario1-03-180-60](https://user-images.githubusercontent.com/98719877/199150848-22a3f127-6d9f-41c1-9e76-bcd8db8757a2.png)

### 240 Threads en 60 segs - 1 request/seg: CPU oscila entre el 50% y 75%, memoria estable entre 22% y 24% en las 3 iteraciones.
![webserver-escenario1-04-240-60](https://user-images.githubusercontent.com/98719877/199150856-0917da9f-4393-418a-8166-f376a31cb79b.png)

### 300 Threads en 60 segs - 1 request/seg: CPU oscila entre el 80% y 100%, memoria estable entre 22% y 24% en las 3 iteraciones.
![webserver-escenario1-05-300-60](https://user-images.githubusercontent.com/98719877/199150864-0bdf6bc4-f006-49f9-905b-492709dd1978.png)

### 360 Threads en 60 segs - 1 request/seg: CPU oscila entre el 80% y 105%, memoria estable entre 22% y 24% en las 3 iteraciones.
![webserver-escenario1-06-360-60](https://user-images.githubusercontent.com/98719877/199150869-9f1eae0b-d6b4-446f-a548-8da487d08c89.png)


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
Al validar las pruebas de carga se evidencia que para esta segunda entrega con implementación en la nube la cantidad de archivos procesados es menor a los resultados presentados en la primera entrega (22 vs 35) y adicionalmente los request por minuto también disminuyeron de aproximadamente 900 a 360.

Lo anterior puede obedecer a los siguientes supuestos:  
* El despliegue y ejecución de las pruebas en esta ocasión se realizó sobre máquinas virtuales con S.O. Debian, a diferencia de la implementación local que se realizó desde contenedores con S.O. Alpine, mucho más liviano.
* La selección de las instancias implementadas en el despliegue que en algunas ocasiones realizaban uso de CPU con núcleo compartido, lo que podría reducir la capacidad de procesamiento.
* Se añadió tiempo de latencia a la carga de imágenes desde la aplicación dado que se implementó un fileServer.
* 


## Consideraciones necesarias para escalar las aplicaciones para que soporte miles de usuarios

Con el objetivo de que la aplicación soporte una gran cantidad de usuarios, el equipo identifica los siguientes puntos que pueden ser claves para cumplir esta meta y deberían ser evaluados en futuras implementaciones:

* El uso de contenedores facilitaría el despliegue de las aplicaciones, su portabilidad y su escalamiento horizontal. Esto permitiría manejar de manera más eficiente los recursos.

* En el componente asíncrono encargado de las tareas de conversión, el uso de más hilos de ejecución permitiría mayor cantidad de archivos procesados en paralelo.

* El cambio del método pub/sub a una cola de mensajes, permitiría lograr el escalamiento horizontal que queremos implementar con los contenedores, evitando multi procesamiento de un mismo archivo.

* El uso de sistemas operativos livianos como Alpine permitirían tener contenedores mas eficientes y rápidos.

## Limitaciones del despliegue

Las limitaciones que evidenció el equipo y que son puntos de mejora para siguientes implementaciones son las siguientes:

* La librería ffmpeg que soporta la conversión de archivos presentó comportamientos erróneos durante el procesamiento de algunos de éstos, comportamiento que no se evidenció en el despliegue de la primera entrega en contenedores con sistema operativo Alpine, a pesar que se trataba de la misma lista de audios.

* El no manejo de las excepciones por parte del proceso worker impactó algunas pruebas deteniendo el procesamiento y el servicio en si mismo.

* El uso de máquinas virtuales agregó complejidad al despliegue, ya que para correr las aplicaciones había que instalar todas las dependencias necesarias para ejecutarla correctamente y si se creaba una nueva máquina virtual se debía repetir el mismo proceso.

* Al principio se intentó usar Docker en una máquina virtual, pero la conexión con la instancia de NFS no pudo ser obtenida dentro del contenedor que alojaba la aplicación. 
