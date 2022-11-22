
## Escenario 1 - Resultados de las pruebas

<img width="515" alt="image" src="https://user-images.githubusercontent.com/98893623/203196032-01da3f3d-7d01-46b8-a93b-ce5782986890.png">

<img width="495" alt="image" src="https://user-images.githubusercontent.com/98893623/203195882-609522f6-516b-4057-9592-34f29cc602b9.png">

<img width="497" alt="image" src="https://user-images.githubusercontent.com/98893623/203195939-7f7ecfd5-1a23-4b76-9660-9f863df3abd3.png">



<image>

<image>

En las iteraciones de cada prueba hacemos 3 loops en Jmeter consecutivos cada uno de 1 minuto y de acuerdo a la cantidad descrita en la columna _Numero de iteraciones por minuto_ de la siguiente tabla. 
En la primera iteración de cada prueba las máquinas aún no han escalado, es decir solo se tiene una VM encendida en el grupo (MIG), en las siguientes iteraciones se envían las pruebas antes de que el balanceador des-escale y llegue de nuevo a una sola instancia.
La alta latencia en las primeras iteraciones de cada prueba hace que el tiempo promedio de cada prueba aumente así como el porcentaje de error.


Las hipótesis que tenemos respecto al alto porcentaje de error de las primeras iteraciones de cada prueba es que se deben a que: (1) la instancia que está encendida recibe mucho tráfico en poco tiempo y no alcanza a responder todos los requests, haciendo que algunos lleguen al time out y (2) que el balanceador de carga envía peticiones a instancias donde la aplicación aún está lista para responder.





## Escenario 1 - Monitoreo Recursos

### Autoescalamiento

...

![entreg4-web-server-01](https://user-images.githubusercontent.com/98719877/203198450-944c043f-a1c3-4198-a375-e4b0edb521ce.png)

### CPU 

...

![entreg4-web-server-02](https://user-images.githubusercontent.com/98719877/203198457-566afe21-9bee-4caf-be01-a49e97b2b65c.png)

### I/O, Network

...

![entreg4-web-server-03](https://user-images.githubusercontent.com/98719877/203198471-766653b6-1014-410c-98dc-118fbccf2692.png)

## Escenario 2 - Resultados de las pruebas

<img width="610" alt="image" src="https://user-images.githubusercontent.com/98893623/203196642-45e437a6-3d8b-4637-8a5e-ff97a75e88fd.png">
<img width="740" alt="image" src="https://user-images.githubusercontent.com/98893623/203196878-41fcbc55-a566-41cf-a947-69b4ffa6bb26.png">
<img width="592" alt="image" src="https://user-images.githubusercontent.com/98893623/203197571-03fa9e83-e618-4512-b81a-76c1d3cce7a0.png">



## Escenario 2 - Monitoreo Recursos

...

### Autoescalamiento

![entreg4-worker-01](https://user-images.githubusercontent.com/98719877/203198654-e760c058-a647-4f13-829b-8476d784b716.png)

...

### CPU

![entreg4-worker-02](https://user-images.githubusercontent.com/98719877/203198665-91b1d015-05ca-44fd-a21c-9ccd74589a30.png)

...

### I/O, Network

![entreg4-worker-03](https://user-images.githubusercontent.com/98719877/203198674-098e6c59-77bd-4c61-901c-8fc989c5eb3e.png)


## Database CPU Utilization:

No se evidencia mayor impacto en la CPU con los niveles de carga de la prueba ......

![entreg4-cloud-sql](https://user-images.githubusercontent.com/98719877/203198868-856e53a3-92bb-4df2-bbd3-66a69283debf.png)

## Evidencia Mensajes Pub/Sub:

![entreg4-pubsub](https://user-images.githubusercontent.com/98719877/203198953-52a3ad27-f03c-4e1c-8e22-4192c320680d.png)

## Evidencia de carga de archivos:

![entreg4-storage](https://user-images.githubusercontent.com/98719877/203198733-49e5f492-2442-41a6-90bd-c41a3ea870b5.png)


## Comparación de los resultados
Al validar las pruebas de carga se evidencia que para esta tercera entrega con implementación de auto escalabilidad de la capa web en la nube utilizando balanceador de carga y un grupo de instancias adminsitrado, los requests por minuto disminuyeron aproximadamente de 360 RPM a 120 RPM y la cantidad de archivos procesados antes de 10 minutos disminuyeron de 22 a 16.

Consideramos que lo anterior se puede deber a:

* El despliegue y ejecución de las pruebas en esta ocasión se realizó sobre máquinas virtuales con S.O. Debian, a diferencia de la implementación local que se realizó desde contenedores con S.O. Alpine, el cual es mucho más liviano.

* Se añadió tiempo de latencia a la carga de imágenes desde el API dado que la implementación de buckets de Cloud Storage adicionó 400ms de upload/download apróximadamente.


## Consideraciones necesarias para escalar las aplicaciones para que soporte miles de usuarios

Con el objetivo de que la aplicación soporte una gran cantidad de usuarios, el equipo identifica los siguientes puntos que pueden ser claves para cumplir esta meta y deberían ser evaluados en futuras implementaciones:

* El uso de sistemas operativos livianos como Alpine permitirían tener contenedores mas eficientes y rápidos.

## Limitaciones del despliegue

Las limitaciones que evidenció el equipo y que son puntos de mejora para siguientes implementaciones son las siguientes:

* La librería ffmpeg que soporta la conversión de archivos presentó comportamientos erróneos durante el procesamiento de algunos de éstos, comportamiento que no se evidenció en el despliegue de la primera entrega en contenedores con sistema operativo Alpine, a pesar que se trataba de la misma lista de audios.

* El no manejo de las excepciones por parte del proceso worker impactó algunas pruebas deteniendo el procesamiento y el servicio en si mismo.

* El uso de máquinas virtuales agregó complejidad al despliegue, ya que para correr las aplicaciones había que instalar todas las dependencias necesarias para ejecutarla correctamente y si se creaba una nueva máquina virtual se debía repetir el mismo proceso. Además, los procesos de inicio de un sistema operativo como Debian aumenta el tiempo de encendido de la aplicación, esto no permite atender las peticiones en el momento que se requiere, sobrecargando una instancia y generando errores.