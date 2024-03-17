## Memoria Dinámica en C

La memoria dinámica se refiere a la asignación de memoria en tiempo de ejecución, utilizando el montón (heap). Esto permite a los programas administrar la memoria que necesitan durante la ejecución y es fundamental para la creación de estructuras de datos dinámicas como listas enlazadas y árboles.

### Funciones de Manejo de Memoria Dinámica

Las funciones de la biblioteca estándar de C para manejar memoria dinámica incluyen:

- `malloc`: Asigna un bloque de memoria, pero no lo inicializa.
- `calloc`: Asigna un bloque de memoria para un arreglo y lo inicializa a cero.
- `realloc`: Cambia el tamaño de un bloque de memoria ya asignado.
- `free`: Libera un bloque de memoria asignado.

### Ejemplos de Uso

#### malloc

```c
#include <stdlib.h>

int main() {
    // Asignar memoria para un arreglo de cuatro enteros
    int *arr = (int*)malloc(4 * sizeof(int));
    if (arr != NULL) {
        // Usar la memoria asignada...
        free(arr); // No olvidar liberar la memoria
    }
    return 0;
}
```
#### calloc

```c
#include <stdlib.h>

int main() {
    // Asignar memoria para un arreglo de cuatro enteros e inicializar a cero
    int *arr = (int*)calloc(4, sizeof(int));
    if (arr != NULL) {
        // Usar la memoria asignada...
        free(arr); // No olvidar liberar la memoria
    }
    return 0;
}
```
#### realloc

```c

#include <stdlib.h>

int main() {
    // Asignar memoria para un arreglo de dos enteros
    int *arr = (int*)malloc(2 * sizeof(int));
    if (arr != NULL) {
        // Cambiar el tamaño del arreglo a cuatro enteros
        arr = (int*)realloc(arr, 4 * sizeof(int));
        // Usar la memoria reasignada...
        free(arr); // No olvidar liberar la memoria
    }
    return 0;
}
```
