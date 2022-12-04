### Objetivo(s)

El objetivo principal del ejercicio es medir el rendimiento de la aplicación audio-converter a través de pruebas de capacidad, carga y estrés.

### Objetivos específicos

* Determinar cual es la cantidad máxima de peticiones HTTP por minuto que puede soportar el API, sin superar un tiempo de respuesta promedio de 1500ms.

* Determinar cual es la cantidad máxima de archivos que pueden ser procesados por la aplicación por minuto, sin que supere 10 minutos en procesar el archivo desde que fué cargado.

### Descripción general

La aplicación permite a los usuarios registrarse, hacer login (autenticarse para usar los servicios), subir archivos de audio para convertirlos a otros formatos (formatos soportados en este iteración: mp3, wav, ogg), descargar los archivos originales y/o los convertidos, consultar sus tareas creadas, consultar tareas específicas, borrar tareas, editar tareas. 

Específicamente se probará el desempeño de la aplicación en:

1. El endpoint tipo POST: permite cargar archivos para su conversión y crear tareas en el backend que ejecutan asincrónamente el proceso de conversión. Se inicia con una carga de 60 peticiones en un periodo de tiempo de 1 minuto, controlando que el tiempo de respuesta promedio no supere los 1500 ms, aumentando la carga progresivamente en 60 RPM hasta superar el tiempo promedio de 1500ms.
2. El componente de conversión de archivos: para este caso se medirá la cantidad promedio de archivos convertidos por minuto, sin que el inicio de la conversión de un archivo supere 10 minutos desde el momento que se recibe la petición. También se inicia con 60 archivos enviados para procesamiento por minuto y se aumentará la carga gradualmente en 60 RPM hasta superar los 10 minutos de procesamiento.

Por cada escenario se hicieron pruebas con por lo menos 5 cargas diferentes (en rampa), por cada una de estas pruebas se hicieron 3 iteraciones para mejorar la confiabilidad de los resultados (Ver las tablas de iteraciones en el [Análisis de Capacidad](https://github.com/magon-miso/MISW-4204-202215-backend-format-converter-tool/wiki/Capacidad-Entrega-4)).

Se escogen estas métricas porque se alinean con lo que puede ser una experiencia de usuario aceptable al utilizar el servicio, que se convierte en uno de los principales criterios y puede estar presente en los potenciales SLAs.

### Tipos de pruebas a realizar
* Pruebas de capacidad
* Pruebas de carga
* Pruebas de estrés

### Criterios de aceptación

Los componente _web-server_ y _worker_ se despliegan en servicios App Engine de GCP, configurando los recursos en el respectivo archivo yaml, mientras que jmeter se despliega en una instancia de compute engine:

| Componente | Servicio       | CPU      | RAM | Disk | Zone       |
|------------|----------------|----------|-----|------|------------|
| web-server | Clud Run       | 2        | 2G  | 10G  | us-west4-b |
| worker     | Clud Run       | 2        | 2G  | 10G  | us-west4-b |
| jmeter     | Compute Engine | i5-10400 | 32G | 1T   | us-west4-b |

Escenarios de Prueba 

| Escenario | Acción                      | Criterio                    | Medida |
|-----------|-----------------------------|-----------------------------|--------|
| 1         |Tiempo de respuesta petición | Tiempo de respuesta máximo  | 1500ms |
| 2         |Conversión archivo           | Tiempo de conversión máximo | 10min |

### Datos de Prueba

Los datos de la prueba estan compuestos por 30 canciones definidas en un dataset y alojadas en la máquina que hospeda a Jmeter para que los pueda acceder de forma aleatoria y un usuario de pruebas con el que se generará el token.

  | Archivo | Tamaño en bits
-- | -- | --
1 | acdc-back-in-black-official-video.mp3 | 10109782
2 | acdc-tnt.mp3 | 7823079
3 | andres-calamaro-loco-videoclip-oficial.mp3 | 7553453
4 | aterciopelados-bolero-falaz-cover-audio.mp3 | 7496269
5 | aterciopelados-el-sortilegio-audio.mp3 | 9098772
6 | aterciopelados-rompecabezas.mp3 | 8060624
7 | boys II men - end of the road.mp3 | 5599488
8 | el-matador.mp3 | 9937388
9 | en-la-ciudad-de-la-furia-remasterizado-2007.mp3 | 12472960
10 | faint-official-music-video-linkin-park.mp3 | 6933602
11 | in-the-end-official-hd-music-video-linkin-park.mp3 | 7790304
12 | led-zeppelin-whole-lotta-love-official-music-video.mp3 | 10230311
13 | los-fabulosos-cadillacs-calaveras-y-diablitos-cover-audio.mp3 | 8697286
14 | los-fabulosos-cadillacs-siguiendo-la-luna-cover-audio.mp3 | 10285289
15 | los-fabulosos-cadillacs-vasos-vacios-official-audio.mp3 | 10504983
16 | mal-bicho.mp3 | 8097167
17 | megadeth-holy-warsthe-punishment-due.mp3 | 13583890
18 | numb-official-music-video-linkin-park.mp3 | 6763605
19 | soda-stereo-el-rito-official-audio.mp3 | 12898313
20 | soda-stereo-nada-personal-official-audio.mp3 | 11106257
21 | soda-stereo-signos-official-audio.mp3 | 10992422
22 | soda-stereo-tratame-suavemente-official-audio.mp3 | 7686964
23 | soda-stereo-un-misil-en-mi-placard-official-audio.mp3 | 7002135
24 | symphony-of-destruction.mp3 | 9096328
25 | te-para-tres-soda-stereo.mp3 | 6478458
26 | the-strokes-last-nite-official-music-video.mp3 | 6340223
27 | the-strokes-reptilia-official-music-video.mp3 | 7082246
28 | the-strokes-someday-official-music-video.mp3 | 6179220
29 | the-strokes-under-cover-of-darkness-official-music-video.mp3 | 9745443
30 | the-strokes-you-only-live-once-official-music-video.mp3 | 5954774

### Configuración del sistema

* **web-server:**  API REST implementada en Flask y desplegada sobre Clud Run de GCP. Se ejecuta sobre Gunicorn configurado con 2 hilos y 5 workers, para un total de 10 requests concurrentes.

![image](https://user-images.githubusercontent.com/98719877/205505295-59a8af1b-df34-46bc-aaa2-6706e60e41c6.png)

* **worker:** Componente de conversión de archivos de audio implementado en Python y desplegado sobre Clud Run de GCP. Se ajustó el componente para ejecutar el proceso en un endpoint y recibir los mensajes de Pub/Sub con una estrategia Push. Se ejecuta sobre Gunicorn configurado con 2 hilos y 5 workers, para un total de 10 requests concurrentes.

![image](https://user-images.githubusercontent.com/98719877/205505340-1c06ca5e-d56a-4899-bd2d-69713302d327.png)

* **Cloud Storage :** servicio de almacenamiento de los archivos de audio para su respectiva carga y descarga desde las instancias web y worker, ubicado en la región las Vegas. 

![image](https://user-images.githubusercontent.com/98719877/204052789-14847831-2b2b-4ab7-9439-e418bed98308.png)

* **Cloud SQL - PostgreSQL:** Contiene la base de datos db-converter para almacenar las tareas de conversión de archivos de audio desde el API y que luego serán actualizadas desde el worker. 

![image](https://user-images.githubusercontent.com/98719877/204052943-02620e38-5c8d-4318-96a5-1da11e815764.png)

* **Cloud Pub/Sub:** servicio de mensajería asíncrona de tareas de conversión entre las instancias web (publisher) y worker (suscriber). El worker ajusta su estrategia de entrega de mensajes Pub/Sub de Pull a Push, es decir, ahora es el tópico quien entrega los mensajes al worker y este los recibe para su procesamiento a través de un endpoint expuesto para tal propósito

![image](https://user-images.githubusercontent.com/98719877/204053140-53399d1c-fcc8-4bef-9357-76a2bb543d9b.png)

![image](https://user-images.githubusercontent.com/98719877/205495728-d07b142a-1d31-4ad9-bc4d-d7a6b781c2e3.png)

* **tester:** Contiene la instancia de JMeter que ejecuta las pruebas de carga/estrés.

**Sistemas de terceros o externos requeridos**: Para el envío de los emails de notificación se usa el servidor de gmail.

### Herramientas para la prueba

* [JMeter](https://jmeter.apache.org/) se usa como herramienta principal para la ejecución de las pruebas. 

* Herramientas de observabilidad de los servicios ofrecidos GCP para medir el comportamiento de los recursos de los diferentes componentes de la aplicación (CPU, memoria y uso de disco).

### Métricas

Para el análisis de los resultados se tienen establecidas las siguientes métricas:

| Métrica | Descripción | 
|---------|-------------|
| Tiempo de Respuesta (Response Time) | Cantidad de usuarios por minuto que puede soportar la aplicación manteniendo un tiempo de respuesta inferior a 1500ms |
| Capacidad de Procesamiento (Throughput) | Cantidad de archivos que pueden ser procesados por la aplicación por minuto, sin exceder un tiempo de procesamiento de 10 minutos por archivo |


### Riesgos

* Dificultad para desplegar y/o configurar sobre los servicios App Engine / Cloud Run de GCP.

* La falta de experiencia del servicio de mensajería Pub/Sub puede llevar a una mala configuración e impacto negativo en el funcionamiento.

* Potencial latencia introducida por transferencia de archivos entre disco local/bucket - bucket/disco local/bucket y/o la base de datos postgresql en modo development.

* La variabilidad en el tamaño de los archivos utilizados puede representar un riesgo en la consistencia de los resultados obtenidos, sin embargo consideramos importante tener en cuenta esta variabilidad de los datos.
