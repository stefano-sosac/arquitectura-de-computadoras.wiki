El propósito de la memoria virtual es la de usar el disco duro como una extensión de la RAM. Esto significa que se puede aumentar el espacio de direcciones disponible para que un proceso se pueda usar. Por lo general, no hay suficiente memoria para almacenar varias aplicaciones al mismo tiempo, como una aplicación de procesamiento de textos, un programa de correo electrónico y un programa de gráficos, además del sistema operativo en sí. La forma más fácil de pensar en la memoria virtual es conceptualizarla como una ubicación de memoria imaginaria en la que el sistema operativo maneja todos los problemas de direccionamiento.

Usando la memoria virtual, su computadora se dirige a más memoria principal de la que realmente tiene, y usa el disco duro para contener el exceso. Esta área en el disco duro se llama archivo de página (page file), porque contiene fragmentos de la memoria principal en el disco duro. La forma más común de implementar la memoria virtual es mediante el uso de paginación, un método en el que la memoria principal se divide en bloques de tamaño fijo y los programas se dividen en bloques del mismo tamaño.

Términos importantes: 

* Dirección virtual: dirección lógica o de programa que utiliza el proceso. Cada vez que la CPU genera una dirección, siempre es en términos de espacio de direcciones virtuales.

* Dirección física: dirección real en memoria.

* Mapeo: el mecanismo mediante el cual las direcciones virtuales se traducen en físicas (muy similar al mapeo de la MC).

* Page frames: bloques en los cuales se divide la memoria principal.

* Páginas: bloques en los cuales se divide la memoria virtual (mismo tamaño que page frames).

* Paginación: proceso de copiar una página virtual del disco a un page frame en la memoria principal.

* Fragmentación: memoria que no se utiliza.

* Fallo de página (page fault): evento que ocurre cuando una página solicitada no está en la memoria principal y debe copiarse en la memoria del disco.

En concreto: la paginación consiste en asignar una memoria física a los procesos en fragmentos de tamaño fijo (page frames) y realizar un seguimiento de dónde residen las distintas páginas del proceso al registrar información en una tabla de páginas. 

La tabla de páginas tiene N filas, donde N es el número de páginas virtuales en el proceso. Si hay páginas del proceso que actualmente no están en la memoria principal, la tabla de páginas lo indica al establecer un bit de validación en 0; si la página está en la memoria principal, el bit de validación se establece en 1. Las páginas de memoria virtual tienen el mismo tamaño que los frames de página de memoria física.

La dirección virtual se divide en 2 campos:

* Campo de página: para representar la página a la que hace referencia.

* Campo de desplazamiento (offset): para representar el desplazamiento dentro de esa página donde se encuentran los datos solicitados. 

Este proceso de traducción de direcciones es similar al que usamos cuando dividimos las direcciones de la memoria principal en campos para los algoritmos de mapeo de caché y similar a los bloques de caché. • Los tamaños de página suelen ser potencias de 2, lo cual simplifica la extracción de números de página y las compensaciones de las direcciones virtuales.

## Ejemplo
Se tiene una memoria virtual con un tamaño de 256 bytes y una memoria física de 4 page frames. Considerar que las páginas tienen un tamaño de 32 bytes y la tabla de páginas es la siguiente:
| Página | Frame | Bit de validación |
|:--------:|:-------:|:-------------------:|
| 0      | 2     | 1                 |
| 1      | -     | 0                 |
| 2      | -     | 0                 |
| 3      | 0     | 1                 |
| 4      | 1     | 1                 |
| 5      | -     | 0                 |
| 6      | -     | 0                 |
| 7      | 3     | 1                 |

Además, se le pide hallar el formato de MV a MP y hallar a qué dirección física ingresa en las siguientes direcciones:
0x0D
0x40
0xE2