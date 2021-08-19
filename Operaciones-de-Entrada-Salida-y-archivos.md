# Buffering para E/S

De manera simplificada, la información se desplaza a través de varias capas antes de llegar al dispositivo de almacenamiento estable como se muestra en la siguiente imagen:

![caminodelosdatos](https://static.lwn.net/images/2011/jm-data-flow.png)

En la parte superior está la aplicación en ejecución que tiene datos que deben ser guardardados en un almacenamiento estable. Esos datos comienzan como uno o más bloques de memoria, o _buffers_, en la propia aplicación. Esos _buffers_ también se pueden entregar a una librería, que puede realizar su propio almacenamiento en _buffer_. Independientemente de si los datos se almacenan en _buffers_ de aplicación o mediante una biblioteca, los datos viven en el espacio de direcciones de la aplicación. La siguiente capa por la que pasan los datos es el kernel, que mantiene su propia versión de una caché de reescritura llamada caché de página. Las páginas desfasadas pueden vivir en la caché de páginas durante un período de tiempo indeterminado, el cual depende de la carga general del sistema y los patrones de E/S. Cuando los datos desfasados finalmente se expulsan de la caché de páginas del núcleo, se escriben en un dispositivo de almacenamiento (como un disco duro). El dispositivo de almacenamiento puede almacenar en _buffer_ los datos en una caché de reescritura volátil. Si se pierde energía mientras los datos están en esta caché, los datos se perderán. Por último, en la parte inferior de la torre está el almacenamiento no volátil. Cuando los datos llega a esta capa, se considera que son "seguros".

