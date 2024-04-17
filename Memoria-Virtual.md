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