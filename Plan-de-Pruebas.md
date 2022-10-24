### Objetivo(s)

El objetivo principal del ejercicio es medir el rendimiento de la aplicación audio-converter a través de pruebas de capacidad, carga y estrés.

### Objetivos específicos

* Obtener a través de pruebas iterativas de rendimiento, el máximo de usuarios por minuto que puede soportar la aplicación, dado un tiempo de respuesta máximo de 1500ms por petición y una infraestructura compuesta por 2G de memoria y 1 CPU 

* Definir mediante pruebas de estrés, cuántos archivos que puede ser procesada por la aplicación por minuto dado un tiempo de procesamiento máximo de 10 minutos por archivo.

### Descripción general

La aplicación permite a los usuarios registrarse, hacer login (autenticarse para usar los servicios), subir archivos de audio para convertirlos a otros formatos (formatos soportados en este iteración: mp3, wav, ogg), descargar los archivos originales y/o los convertidos, consultar sus tareas creadas, consultar tareas específicas, borrar tareas, editar tareas. 

Específicamente vamos a probar la capacidad y desempeño de la aplicación en:
1. El endpoint tipo POST que permite cargar archivos para su conversión y que crear tareas en el back que se ejecutan posteriormente. Para este caso se inicia con una carga de 300 peticiones en un periodo de tiempo de 1 minuto, controlando que el tiempo de respuesta no ecceda los 1500 ms.
2. El componente de conversión de archivos. En este caso se medirá la cantidad máxima de archivos convertidos en un periodo de 1 minuto, sin que el inicio de la conversión de un archivo supere 10 minutos.

Se escogen estas métricas porque se alinean con lo que puede ser una experiencia de usuario aceptable al usar el servicio, que se convierte en  uno de los principales criterios y puede estar presente en los SLAs que hagan parte del proyecto.

### Tipos de pruebas a realizar
* Pruebas de capacidad
* Pruebas de carga
* Pruebas de estrés

### Criterios de aceptación

Características de la máquina que aloja la herramienta de conversión

| Característica    | Valor       | 
|-------------------|-------------|
| CPU               | 1.0         |
| RAM               | 2G          |
| Disk space        | 10G         |
| OS                | Alpine      |

Características de la máquina que aloja la herramienta Jmeter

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

### Datos de prueba

Los datos de la prueba estan compuestos por 30 canciones definidas en un dataset y alojadas en la máquina local para que los pueda acceder Jmeter de forma aleatoria y un usuario de pruebas con el que se generará el token.

### Iteraciones
Se realiza un total de 5 iteraciones para el primer escenario y 2 para el segundo escenario.

### Configuración del sistema
**Descripción general de la arquitectura**

Como arquitectura de la aplicación se tiene un API REST que recibe las solicitudes desde un cliente, que en este caso de pruebas será JMeter. El API REST se encarga de la autenticación de usuarios y de ejecutar las solicitudes no relacionadas a la conversión de los archivos. 

Las solicitudes relacionadas a tareas para conversión de archivos se persisten en la base de datos usando un motor de Postgres y su ejecución se encola usando una táctica de pubsub con el broker de mensajería Redis, para luego ser recibidas por el componente _Audio Converter_ que se encarga del proceso de conversión.

Existe un componente _Monitor_ creado para medir el estado de los recursos de la máquina sobre la que están corriendo. 

El despliegue de los componentes se hace usando contenedores de Docker, teniendo los siguientes contenedores:
* **web-converter:**  Corre sobre una distribución Alpine de Linux, tiene 2G de memoria, 10GB de disco duro y 1 CPU. Contiene la API REST y el componente de conversión, ambos implementados en Flask, ejecutado sobre Nginx y Guicorn (configurado con 2 hilos y 5 workers, para un total de 10 requests concurrentes).
* **db-converter:** Contiene la base de datos de Postgres. Usa la imagen oficial de [Postgres](https://hub.docker.com/_/postgres) en Dockerhub que corre sobre la distribución Alpine de Linux.
* **redis-converter:** Contiene la instancia de Redis. Usa la imagen oficial de [Redis](https://hub.docker.com/_/redis) en Dockerhub que corre sobre la distribución Alpine de Linux.
* **tester:** Contiene la instancia de JMeter que ejecuta las pruebas de carga/estrés.

**Sistemas de terceros o externos requeridos**: Para el envío de los emails de notificación se usa el servidor de gmail.

### Herramientas para la prueba

[JMeter](https://jmeter.apache.org/) se usa como herramienta principal para la ejecución de las pruebas. 

Script monitor.py que nos arroja el comportamiento de la CPU, Memoria y uso de disco de la aplicación

### Métricas

Para el análisis de los resultados se tienen establecidas las siguientes métricas:

* Cantidad de usuarios por minuto que puede soportar la aplicación manteniendo un tiempo de respuesta inferior a 1500ms
* Cantidad de archivos que pueden ser procesados por la aplicación por minuto, sin exceder un tiempo de procesamiento de 10 minutos por archivo.

### Riesgos

* Los contenedores que se ejecutan consumen los recursos de la máquina host, que pueden llegar a su máximo y afectar el desempeño de los contenedores
* La variabilidad en el tamaño de los archivos utilizados puede representar un riesgo en la consistencia de los resultados obtenidos, sin embargo consideramos importante tener en cuenta la variabilidad de los datos.