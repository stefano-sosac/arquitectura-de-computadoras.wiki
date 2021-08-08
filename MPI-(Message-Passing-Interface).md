El modelo de programacion MPI es una abstracción de un sistema con mútiples unidades de procesamiento que no comparten un espacio de memoria con irecciones
común a todos. En este modelo, cada procesador se comunica uno con otro de forma independiente y cuentan con una memoria independiente que solo ellos pueden accesar. 

# Tipos de dato de MPI

Los **datatype** son tipos de datos predefinidos de MPI que corresponden a tipos de datos ya definidos en C. Estos se muestran en la tabla siguiente:

|   Tipo de dato en MPI  |         Tipo de dato en C        |
|:----------------------:|:--------------------------------:|
|        MPI_CHAR        |            signed char           |
|        MPI_SHORT       |         signed short int         |
|         MPI_INT        |            signed int            |
|        MPI_LONG        |          signed long int         |
|    MPI_LONG_LONG_INT   |           long long int          |
|    MPI_UNSIGNED_CHAR   |           unsigned char          |
|   MPI_UNSIGNED_SHORT   |        unsigned short int        |
|      MPI_UNSIGNED      |           unsigned int           |
|    MPI_UNSIGNED_LONG   |         unsigned long int        |
| MPI_UNSIGNED_LONG_LONG |      unsigned long long int      |
|        MPI_FLOAT       |               float              |
|       MPI_DOUBLE       |              double              |
|     MPI_LONG_DOUBLE    |            long double           |
|        MPI_WCHAR       |             wide char            |
|       MPI_PACKED       |       tipo de dato especial      |
|        MPI_BYTE        | tipo de dato de tamaño de 1 byte |

Los ultimos 2 datos de la tabla no tiene un equivalente exacto an C. 

# Funciones básicas de MPI

El modelo de programacion MPI utiliza [funciones propias](https://www.mpich.org/static/docs/v3.3/www3/) para poder ralizar la configuración de threads y la comunicación entre ellos. A continuación se listan algunas de las funciones basicas de MPI.

## Inicialización y finalización

1. `MPI_Init`

Inicializa la estructura de comunicacion de MPI entre los procesos. Ninguna función de comunicación MPI funcionará sin esta instrucción al inicio del programa.

```c
int MPI_Init(int *argc, char ***argv)
```

Donde:

* `argc` es el puntero al número de argumentos.
* `argv` es el puntero al vector de argumentos.

2. `MPI_Comm_size`

Determina el tamano del comunicador seleccionado, es decir, el número de procesos que están actualmente asociados a este.

```c
int MPI_Comm_size(MPI_Comm comm, int *size)
```

Donde:

* `comm` es el comunicador.
* `size` es el número de procesos.

3. `MPI_Comm_rank`

Determina el _rank_ (identificador) del proceso que lo llama dentro del comunicador seleccionado.

```c
int MPI_Comm_rank(MPI_Comm comm, int *rank)
```

Donde:

* `comm` es el comunicador.
* `rank` es el identificador del procesos.

4. `MPI_Finalize`

Corta la comunicación entre los procesos y elimina los tipos de datos creados para ello.

```c
int MPI_Finalize(void)
```

## Comunicación punto a punto

1. `MPI_Send`

Envía datos desde un nodo a otro.

```c
int MPI_Send(const void *buf, int count, MPI_Datatype datatype, int dest, int tag, MPI_Comm comm)
```

Donde:

* `buf` es un buffer que contiene los datos a enviar.
* `count` es la cantidad de datos a enviar.
* `datatype` es el tipo de dato a enviar.
* `dest` es el rank o identificador del proceso que debe recibir los datos.
* `tag` es un mensaje que permite distinguir los distintos mensajes posibles de un mismo origen.
* `comm` especifica el tipo de comunicacion usada.

2. `MPI_Recv`

Recibe datos desde un nodo a otro.

```c
int MPI_Recv(void *buf, int count, MPI_Datatype datatype, int source, int tag, MPI_Comm comm, MPI_Status *status)
```

* `buf` es un buffer que contiene los datos a recibir.
* `count` es la cantidad de datos que se espera recibir.
* `datatype` es el tipo de dato a recibir.
* `dest` es el rank o identificador del proceso que envió los datos.
* `tag` es un mensaje que permite distinguir los distintos mensajes posibles de un mismo origen.
* `comm` especifica el tipo de comunicacion usada.
* `status` es una estructura que contiene información sobre la comunicación.

# Ejemplo

Para compilar y ejecutar los ejemplos deberá tener instalado `mpicc` y `mpirun`. Si no los tiene, los puede instalar con el siguiente comando:

```shell
sudo apt update
sudo apt install mpich
```

## Hola Mundo

El siguiente código se ejecutará en la cantidad de procesos que se indiquen:

```c
#include <mpi.h>
#include <stdio.h>

int main(int argc, char **argv)
{
    // Inicializar el entorno MPI
    MPI_Init(NULL, NULL);

    // Obtener el número de procesos
    int world_size;
    MPI_Comm_size(MPI_COMM_WORLD, &world_size);

    // Obtener el rank del proceso
    int world_rank;
    MPI_Comm_rank(MPI_COMM_WORLD, &world_rank);

    // Obtener el nombre del procesador
    char processor_name[MPI_MAX_PROCESSOR_NAME];
    int name_len;
    MPI_Get_processor_name(processor_name, &name_len);

    // Imprimir hola mundo
    printf("Hola mundo desde el procesador %s, rank %d de %d procesadores\n", processor_name, world_rank, world_size);

    // Finalizar el entorno MPI
    MPI_Finalize();
}
```

Para compilar:

```shell
mpicc mpihelloworld.c -o mpihelloworld
```
Para ejecutar en 4 procesos:
```shell
mpirun -np 4 ./mpihelloworld
```

## Norma-2

La norma-2 de la diferencia de dos vectores de tamaño N se calcula de la siguiente manera:

![norma2](http://www.sciweavers.org/upload/Tex2Img_1628373258/render.png)