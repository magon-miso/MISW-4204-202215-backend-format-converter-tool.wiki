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
![modelo_contexto](https://user-images.githubusercontent.com/98893623/197401931-3a805237-3225-4666-b7db-acfad1b1ec1c.png)
