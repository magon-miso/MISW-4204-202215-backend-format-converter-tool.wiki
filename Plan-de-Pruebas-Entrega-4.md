### Objetivo(s)

El objetivo principal del ejercicio es medir el rendimiento de la aplicación audio-converter a través de pruebas de capacidad, carga y estrés.

### Objetivos específicos

* Obtener a través de pruebas iterativas de rendimiento, el máximo de usuarios por minuto que puede soportar la aplicación, sin superar un tiempo de respuesta de 1500ms por petición.

* Definir mediante pruebas de estrés, cuántos archivos pueden ser procesados por la aplicación por minuto dado un tiempo de procesamiento máximo de 10 minutos por archivo.

### Descripción general

La aplicación permite a los usuarios registrarse, hacer login (autenticarse para usar los servicios), subir archivos de audio para convertirlos a otros formatos (formatos soportados en este iteración: mp3, wav, ogg), descargar los archivos originales y/o los convertidos, consultar sus tareas creadas, consultar tareas específicas, borrar tareas, editar tareas. 

Específicamente vamos a probar la capacidad y desempeño de la aplicación en:

1. El endpoint tipo POST que permite cargar archivos para su conversión y que crear tareas en el back que se ejecutan posteriormente. Para este caso se inicia con una carga de 60 peticiones en un periodo de tiempo de 1 minuto, controlando que el tiempo de respuesta no ecceda los 1500 ms, dicha carga se aumenta progresivamente.
2. El componente de conversión de archivos. En este caso se medirá la cantidad promedio de archivos convertidos por minuto, sin que el inicio de la conversión de un archivo supere 10 minutos desde el momento que se recibe la petición. Se iniciará con 60 archivos enviados para procesamiento y se aumentará la carga gradualmente.

Por cada escenario se hicieron pruebas con por lo menos 5 cargas diferentes (en rampa), por cada una de estas pruebas se hicieron por lo menos 3 iteraciones para mejorar la confiabilidad de los resultados. (Ver las tablas de iteraciones en el [Análisis de Capacidad](https://github.com/magon-miso/MISW-4204-202215-backend-format-converter-tool/wiki/Capacidad-Entrega-4)).

Se escogen estas métricas porque se alinean con lo que puede ser una experiencia de usuario aceptable al usar el servicio, que se convierte en  uno de los principales criterios y puede estar presente en los SLAs que hagan parte del proyecto.

### Tipos de pruebas a realizar
* Pruebas de capacidad
* Pruebas de carga
* Pruebas de estrés

### Criterios de aceptación

Para los componente _web-server_ y _converter_ se crearon 2 máquinas virtuales de GCP (Compute Engine), cada una con las siguientes características:

| Característica    | Valor       | 
|-------------------|-------------|
| Tipo VM           | e2-small |
| CPU               | 2 CPU Virtuales         |
| RAM               | 2G          |
| Disk space        | 10G         |
| Imagen OS | Debian GNU/Linux 11 (bullseye) |
| Zona | us-west4-b |

Características de la máquina que aloja la herramienta Jmeter:

| Característica    | Valor       | 
|-------------------|-------------|
| CPU               | i5-10400 CPU|
| RAM               | 32G          |
| Disk space        | 1T         |
| OS                | Windows      |

Primer escenario
| Acción             | Tiempo de respuesta máximo | 
|--------------------|----------------------------|
| Tiempo de respuesta petición | 1500ms                     |

Segundo escenario
| Acción             | Tiempo de conversión máximo | 
|--------------------|-----------------------------|
| Conversión archivo | 10min                      |

### Datos de Prueba

Los datos de la prueba estan compuestos por 30 canciones definidas en un dataset y alojadas en la máquina que hospeda a Jmeter para que los pueda acceder de forma aleatoria y un usuario de pruebas con el que se generará el token.

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/cesar/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/cesar/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{mso-number-format:0;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">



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



</body>

</html>



### Iteraciones
En la siguiente tabla se muestran las iteraciones que se llevaron a cabo en cada escenario por prueba. En cada escenario se hicieron pruebas con por lo menos 5 cargas diferentes (en rampa), por cada una de estas pruebas se hicieron por lo menos 3 iteraciones para mejorar la confiabilidad de los resultados (Ver las tablas de iteraciones en el [Análisis de Capacidad](https://github.com/magon-miso/MISW-4204-202215-backend-format-converter-tool/wiki/Capacidad-Entrega-4)).

### Configuración del sistema
**Descripción general de la arquitectura**

Como arquitectura de la aplicación se tiene un API REST que recibe las solicitudes desde un cliente, que en este caso de pruebas será JMeter. El API REST se encarga de la autenticación de usuarios y de ejecutar las solicitudes no relacionadas a la conversión de los archivos. 

Las solicitudes relacionadas a tareas para conversión de archivos se persisten en la base de datos usando un motor de Postgres que provee CGP en su servicio Clou SQL y su ejecución se encola usando una táctica de pubsub con el servicio de PUB/SUB de GCP, para luego ser recibidas por el componente _Audio Converter_ que se encarga del proceso de conversión.

El despliegue de los componentes se hace utilizando los siguientes servicios en alta disponibilidad ofrecidos por GCP: Compute Engine, Managed Instance Group, Cloud Load Balancer, Cloud SQL, Cloud Storage y Cloud Pub/Sub.

* **Configuración grupos de instancias:** Se crearon dos grupos de instancias, la primera con la imagen base del web server y el segundo con la imagen base del worker, la configuración que se propuso para estos componente es la siguiente. También se configuraron en dos zonas para mejorar la disponibilidad:

Grupos de instancias

![image](https://user-images.githubusercontent.com/99229818/203197781-ce3e3d6b-9974-4aa0-aeb6-fe7f0bc3542a.png)

![Configuración escala automática](https://user-images.githubusercontent.com/99229818/201755084-7be53fff-b5e0-47a1-94e1-e4b1ed95e0c9.png)

Configuración en dos zonas de disponibilidad

![image](https://user-images.githubusercontent.com/99229818/203197249-4282af37-c38c-495c-986f-bae0fb078809.png)


Se estableció una instancia por defecto para atender las peticiones y una métrica del 60% de CPU para disparar el escalado, se puede escalar hasta tres instancias

* **Balanceador de carga:** al balanceador de carga se le asignó como backend el grupo de instancias y se estipuló el tiempo de timeout, se agregó una configuración de health checks y se estableció el máximo de request por segundo en 60 con una tasa de utilización del 80% la cual define el punto donde se van a comenzar a redirigir las peticiones a otras instancias.

Front-end balanceador

![image](https://user-images.githubusercontent.com/99229818/203197598-7db5adb7-013f-479d-ba80-f780654be6f4.png)

Back-end balanceador

![Backend-balanceador](https://user-images.githubusercontent.com/99229818/201757080-50e97c34-b185-4541-9e35-dff684de673b.png)

* **web-server:**  Contiene la API REST implementada en Flask. Corre sobre una VM de GCP (Compute Engine) con una distribución Debian GNU/Liux 11, de tipo e2-small con 2 CPU virtuales, 4GB de memoria y 10GB de disco duro. Se ejcuta sobre Gunicorn configurado con 2 hilos y 5 workers, para un total de 10 requests concurrentes.

* **worker:** Contiene el componente de conversión de archivos de audio implementado en Python. Corre sobre una VM de GCP (Compute Engine) con una distribución Debian GNU/Liux 11, de tipo e2-small con 2 CPU virtuales, 4GB de memoria y 10GB de disco duro. 

* **Cloud Storage :** servicio de almacenamiento de los archivos de audio para su respectiva carga y descarga desde las instancias web y worker, ubicado en la región las Vegas. .

* **Cloud SQL - PostgreSQL:** Contiene la base de datos db-converter para almacenar las tareas de conversión de archivos de audio desde el API y que luego serán actualizadas desde el worker. 

* **Cloud Pub/Sub:** servicio de mensajería asíncrona de tareas de conversión entre las instancias web (publisher) y worker (suscriber).

Topics

![image](https://user-images.githubusercontent.com/99229818/203199435-fe532c2e-a72d-45de-9733-24c0b76c96bb.png)

Subscripciones

![image](https://user-images.githubusercontent.com/99229818/203199532-ce7612ec-482f-45c0-8439-55fcd85cb445.png)


* **tester:** Contiene la instancia de JMeter que ejecuta las pruebas de carga/estrés.

**Sistemas de terceros o externos requeridos**: Para el envío de los emails de notificación se usa el servidor de gmail.

### Herramientas para la prueba

[JMeter](https://jmeter.apache.org/) se usa como herramienta principal para la ejecución de las pruebas. 

Herramientas de monitoreo de las VMs que ofrece GCP par medir el comportamiento de la CPU, Memoria y uso de disco de la aplicación.

### Métricas

Para el análisis de los resultados se tienen establecidas las siguientes métricas:

* Cantidad de usuarios por minuto que puede soportar la aplicación manteniendo un tiempo de respuesta inferior a 1500ms
* Cantidad de archivos que pueden ser procesados por la aplicación por minuto, sin exceder un tiempo de procesamiento de 10 minutos por archivo.

### Riesgos

* La variabilidad en el tamaño de los archivos utilizados puede representar un riesgo en la consistencia de los resultados obtenidos, sin embargo consideramos importante tener en cuenta la variabilidad de los datos.

* Potencial latencia introducida por transferencia de archivos entre disco local/bucket - bucket/disco local/bucket y/o la base de datos postgresql en modo development.

* Dificultad en la integración con Cloud Storage de Google

* Dificultad en evidenciar la salud de la máquina que aloja el worker, ya que no contiene un servidor web que nos exponga el estado de la VM.

* El desconocimiento del servicio de mensajería Pub/Sub puede llevar al equipo a una mala configuración, por ende defectos en el funcionamiento.
