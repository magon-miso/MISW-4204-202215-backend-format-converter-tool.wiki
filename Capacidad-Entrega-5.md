## Escenario 1 - Resultados de las pruebas

Para cada prueba realizamos 3 iteraciones con el fin de tener datos que tengan una mayor validez, como se observa en la tabla de resultados de iteración por prueba.

En cada prueba realizada iniciamos en 60 requests por minuto, sin embargo inmediatamente observamos que el promedio de respuesta superaba de manera importante la métrica de 1500 ms, por lo que tomamos la decisión de ir decreciendo en 15 requests por minuto para tratar de encontrar la cantidad de requests con los cuales se cumpliera el tiempo de respuesta esperado.

Sin embargo, aún enviando una sola solicitud se superaban los 1500ms de respuesta. Más detalles de este comportamiento se detallan en los apartados siguientes.

Para el escenario 1, evidenciamos que la mejor configuración usando servicios de GCP la alcanzamos en la entrega 4, utilizando MIGs de Compute Engine para desplegar el API.

<img width="512" alt="image" src="https://user-images.githubusercontent.com/98893623/205521114-890648e7-6930-4b6a-8cc0-39a16616c42a.png">

<img width="662" alt="image" src="https://user-images.githubusercontent.com/98893623/205521164-692ccdeb-bd31-4263-9c02-635d4330087d.png">



## Escenario 1 - Monitoreo Recursos

Para las 3 iteraciones se evidencia que la utilización de la CPU no supera el 10%, con excepción del pico cercano al 20% ocasionado por el vencimiento del token durante la tercera iteración de la prueba de 45 RPM. 

Con respecto a la utilización de la memoria, esta permanece estable por debajo del 50%, con excepción de la caida al 25% ocasionada por el vencimiento del token durante la tercera iteración de la prueba de 45 RPM. 

![entrega5-webserver-01](https://user-images.githubusercontent.com/98719877/205520186-36b1e6a8-c923-405f-92a8-818b7b5ea490.png)


## Escenario 2 - Resultados de las pruebas

En este escenario, a diferencia del anterior, tuvimos mejoras ya que se logró incrementar la cantidad de archivos procesados por minuto llegando. En este la comparación con la entrega anterior se dificulta por el tiempo agregado por el API al cargar los archivos y agregar la tarea de conversión.

Sin embargo, aunque el tiempo desde que el archivo era cargado al Cloud Storage hasta el momento en que era convertido no superó los 40 segundos en su máximo, no continuamos aumentando el número de requests por el tiempo que agregaba el API en la respuesta total, que en varios casos superaba los 3 minutos de respuesta por requests en promedio.

<img width="606" alt="image" src="https://user-images.githubusercontent.com/98893623/205524034-363a3b13-1f09-473d-8204-7acb568399bf.png">

<img width="548" alt="image" src="https://user-images.githubusercontent.com/98893623/205523605-fb7fe7d9-b98c-4a19-a890-a43dc4cd7382.png">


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

Al ejecutar las pruebas de carga de esta última entrega, se evidencia que al desplegar el web-server en Cloud Run, el tiempo promedio de respuesta aumentó considerablemente desde el inicio de las pruebas (60 requests por minuto), lo que nos obligó a descender de nuestra escala de pruebas tradicional a 45 RPM, 30 RPM y 15 RPM sin lograr la métrica objetivo de 1500 ms respuesta promedio. De acuerdo a lo anterior, pasamos de 420 RPM atendidos por debajo de los 1500 ms a 0 RPM.

Para tratar de mitigar esta importante pérdida de performance, el equipo ejecutó las siguientes estrategias sin obtener el resultado esperado:

* Afinamiento de los workers y threads de gunicorn en Dockerfile (1/2, 2/2, 5/2).

* Ajuste del SO del container en Dockerfile (3.10-slim, 3.11-slim-bullseye, 3.11-slim-buster) 

* Se ajustó el servicio Cloud Run del web-converter para que la CPU siempre estuviese aprovisionada (CPU is always allocated)

El equipo considera que esta pérdida de performance puede estar relacionada con el balanceador de carga automático de Cloud Run o algún tema de configuración del servicio web-converter.

En el segundo escenario se evidenció una mejora en los tiempos de procesamiento, sin embargo, consideramos que esta aplicación no estaba usando todas sus capacidades dedo el delay en la llegada de las peticiones por el mal funcionamiento del web converter, por esta razón no es posible determinar con exactitud la mejora en la cantida de archivos procesados, a pesar que se evidenció que los ajustes de la estrategia de entrega de mensajes Pub/Sub (de pull a push) y la implementación del worker como un endpoint para procesar los mensajes de la cola, generaron un importante impacto en el performance de las tareas de conversión.

## Consideraciones necesarias para escalar las aplicaciones para que soporte miles de usuarios

Con el objetivo de que la aplicación soporte una gran cantidad de usuarios, el equipo identifica los siguientes puntos que pueden ser claves para cumplir esta meta y deberían ser evaluados en futuras implementaciones:

* Realizar pruebas de configuración de los framework con los que se elaboró la aplicación, con el fin de identificar la configuración más óptima.

* Revisar detalladamente la documentación de Cloud Run, buscando identificar posibles defectos en la creación de las instancias. Esto principalmente porque creemos que la demora en la respuesta del API se debe a una mala configuración.

* Medir de manera precisa los límites de una instancia de la aplicación, con el fin de identificar el número de instancias que atenderán los usuarios esperados

* Optimizar el tiempo promedio del request, separando a una tarea asíncrona la carga del archivo original en Cloud Storage, y una vez esté cargado se envíe el mensaje a la cola para ser procesado por el(los) worker(s).

* Probar otras tecnologías para la creación del web server, puede que haya mejores opciones en lenguajes de programación, frameworks y sistemas operativos.


## Limitaciones del despliegue

A continuación las limitaciones evidenciadas por el equipo y que son aspectos a mejorar:

* Dificultad en el despliegue utilizando App Engine, por lo que se hizo necesario desplegar en Cloud Run.

* Dificultad en el funcionamiento del web-server en Cloud Run, probablemente relacionado con el load balancing automático o generado por algún tema de configuración.
