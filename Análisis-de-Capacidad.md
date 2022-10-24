### Análisis de Capacidad - Escenario 1

Para el primer escenario el objetivo es encontrar el número máximo de requests por minuto que puede atender la herramienta sin superar los 1500 ms promedio de respuesta.

Para ello configuramos en la herramienta de pruebas JMeter con los siguientes parámetros de threads por minuto, obteniendo la respectiva media de respuesta en ms: 

| Threads  | Requests/seg| Tiempo promedio (ms) |  
|----------|-------------|----------------------|
| 300 |  5 |  279 |
| 600 | 10 |  338 |
| 720 | 12 | 1132 |
| 780 | 13 |  650 |
| 840 | 14 | 1510 |
| 900 | 15 | 6664 |

![Tiempo Promedio (ms) vs Concurrencia (request/seg)](https://user-images.githubusercontent.com/98719877/197449122-3c924795-f885-4e7f-bd2f-c570e687e164.png)

La herramienta de conversión de formatos de audio esta en capacidad de atender apróximadamente 840 requests por minuto con un tiempo respuesta promedio inferior a 1.5 segundos.

### Análisis de Capacidad - Escenario 2

Para el segundo escenario el objetivo es encontrar el número máximo de archivos que puede procesar la herramienta por minuto. Para facilitar esta revisión, se implementó en el audio converter un log que presenta la diferencia de tiempos entre la carga del archivo y el inicio de su conversión. Posteriormente se configuró la herramienta de pruebas JMeter con los siguientes parámetros de threads por minuto: 

| Threads  | Requests/seg| Archivos prom / min |  
|----------|-------------|----------------|
| 300 |  5 |  35 |
| 420 | 10 |  35 |

**300 Threads**

![Archivos procesados por minuto para 300 Threads/min](https://user-images.githubusercontent.com/98719877/197449658-edb600ad-5716-4733-a236-bbb9db6fceb4.png)

**420 Threads**

![Archivos procesados por minuto para 420 Threads/min](https://user-images.githubusercontent.com/98719877/197449754-13598a2a-fbcb-4f9b-aaa6-70ee870d4dc2.png)

Las gráficas evidencias que indepeniente de la concurrencia, el promedio de archivos procesados por minuto es de apróximadamente 35, esto se explica porque el procesamiento asíncrono solo es atendido por un proceso de manera secuencial.

Teniendo en cuenta lo anterior, proponemos mejorar el desempeño de la aplicación implementando un tópico por formato origen-destino de conversión y su respectivo proceso suscriptor para ser desplegado cada uno en su respectivo contenedor. Los tópicos y sus respectivos suscriptores serían: mp3-wav, mp3-ogg, wav-mp3, wav-ogg, ogg-mp3, ogg-wav.

 