## Escenario 1 - Monitoreo Recursos

![webserver-escenario1-01-60-60](https://user-images.githubusercontent.com/98719877/199150829-bcb439ae-8cac-4514-8baa-aa035e17678e.png)

![webserver-escenario1-02-120-60](https://user-images.githubusercontent.com/98719877/199150844-1c46bff1-7912-42b6-9f46-0cd548438454.png)

![webserver-escenario1-03-180-60](https://user-images.githubusercontent.com/98719877/199150848-22a3f127-6d9f-41c1-9e76-bcd8db8757a2.png)

![webserver-escenario1-04-240-60](https://user-images.githubusercontent.com/98719877/199150856-0917da9f-4393-418a-8166-f376a31cb79b.png)

![webserver-escenario1-05-300-60](https://user-images.githubusercontent.com/98719877/199150864-0bdf6bc4-f006-49f9-905b-492709dd1978.png)

![webserver-escenario1-06-360-60](https://user-images.githubusercontent.com/98719877/199150869-9f1eae0b-d6b4-446f-a548-8da487d08c89.png)

## Escenario 2 - Monitoreo Recursos

![worker-escenario2-01-60-60](https://user-images.githubusercontent.com/98719877/199150878-5ea27139-a8b5-44ae-8530-a8c8d5d80b3a.png)

![worker-escenario2-02-120-60](https://user-images.githubusercontent.com/98719877/199150954-7f46d3ce-7ceb-436f-9948-e8b24f7d5d99.png)

![worker-escenario2-03-180-60](https://user-images.githubusercontent.com/98719877/199150969-96aa583c-8f28-4565-8484-16976d4d0a64.png)

![worker-escenario2-04-240-60](https://user-images.githubusercontent.com/98719877/199150984-a6a34eac-a908-4958-8827-70f71b2342e9.png)


## Comparación de los resultados

## Consideraciones necesarias para escalar las aplicaciones para que soporte miles de usuarios

Con el objetivo de que la aplicación soporte una gran cantidad de usuarios, el equipo identifica los siguientes puntos que pueden ser claves para cumplir esta meta y deberían ser evaluados en futuras implementaciones:

* El uso de contenedores facilitaría el despliegue de las aplicaciones, su portabilidad y su escalamiento horizontal. Esto permitiría manejar de manera más eficiente los recursos.

* En el componente asíncrono encargado de las tareas de conversión, el uso de más hilos de ejecución permitiría mayor cantidad de archivos procesados.

* El cambio del método pub/sub a una cola de mensajes, permitiría lograr el escalamiento horizontal que queremos implementar con los contenedores.

* El uso de sistemas operativos livianos como Alpine permitirían tener contenedores mas eficientes y rápidos.

## Limitaciones del despliegue

Las limítaciones que evidenció el equipo y que son puntos de mejora para siguientes implementaciones son las siguientes:

* La librería que soporta la conversión de archivos presentó comportamientos erroneos con algunos archivos, comportamientos que no se evidenciaron en los contenedores que tenían a Alpine como sistema operativo.

* El no manejo de las excepciones hacía que en algunas pruebas los procesos pararan y dejara de convertir archivos

* El uso de máquinas virtuales agregó complejidad al despliegue, ya que para correr las aplicaciones había que instalar todas las dependencias necesarias para ejecutarla correctamente y si se creaba una nueva máquina virtual se debía seguir repetir el mísmo proceso.

* Al principio se intentó usar Docker en una máqina virtual, pero la conexión con la instancia de NFS no pudo ser obtenida dentro del contenedor que alojaba la aplicación. 