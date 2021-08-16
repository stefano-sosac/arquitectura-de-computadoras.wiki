# Introducción

**POSIX threads**, por lo general llamados **pthreads**, es un modelo de ejecución en paralelo, que permite que un programa pueda controlar múltiples flujos de trabajo (_threads_) en simultáneo. Un _thread_ se compone de un _ID_, un _program counter_, un conjunto de registros, y una pila o _stack_. Los _threads_ comparten el segmento de código (**.text**), el segmento de datos (**.data**), y otros recursos del sistema operativo como archivos abiertos y señales, con otros _threads_ que estén **dentro del mismo proceso**. Por lo general, un proceso solo dispone de un _thread_, pero si despliega múltiples _threads_, podrá realizar más de una tarea en simultáneo.

## Beneficios

* Capacidad de respuesta:
Implementar una aplicación con varios _threads_ permite que el programa continue su ejecución incluso si parte de este está bloqueado, o está ejecutando una operación extensa. De esta forma se incrementa la capacidad de respuesta.
* Compartir recursos:
Por defecto, los _threads_ comparten memoria y otros recursos del proceso al que pertenecen. El beneficio de compartir el segmento de código y datos es que permite a la aplicación tener varios _threads_ trabajando dentro de un mismo espacio de direcciones.
* Economía:
Alojar memoria y recursos para crear un proceso es costoso. Como los _threads_ comparten recursos es menos costoso desplegar _threads_ y commutar entre estos.
* Uso de arquitecturas de varios procesadores:
En estas arquitecturas hay una cantidad de _threads_ por procesador y eso permite aumentar el paralelismo de la aplicación.

# Funciones básicas del API

El API y su uso puede variar según el sistema operativo que se use. Para los ejemplos que se van a presentar se hará uso del API para sistemas operativos basados en Linux, en específico, para Ubuntu 18.04, por medio de la librería `pthread.h`. El modelo de programacion con _pthreads_ utiliza [funciones propias](https://pubs.opengroup.org/onlinepubs/7908799/xsh/pthread.h.html) para poder ralizar la configuración de threads y la comunicación entre ellos. 


1. `pthread_create` 

Se emplea para crear un _thread_, en caso este sea creado de forma exitosa devolverá `0`. Imagine que su programa consta de dos funciones que tienen que ejecutar algo de forma permanente. 

```c
#include <stdio.h>
#include <unistd.h>

void fun1()
{
    int i = 0;
    while (1)
    {
        sleep(1);
        printf("fun1 iteración %d\n", i);
        i++;
    }
}

void fun2()
{
    int i = 0;
    while (1)
    {
        sleep(1);
        printf("fun2 iteración %d\n", i);
        i++;
    }
}

int main()
{
    fun1();
    fun2();
    return 0;
}
```

Si usted compila el programa y lo ejecuta, notará que la función `fun2` nunca se ejecuta, pues el programa es puramente secuencial y `fun1` nunca termina de ejecutarse. Para poder usar las dos funciones en simultáneo se requiere de por lo menos un _thread_ que corra en simultáneo que la función principal, y para esto se hará uso de la función `pthread_create`.

```c
int pthread_create(pthread_t *thread, const pthread_attr_t *attr, void *(*start_routine)(void*), void *arg)
```
Donde:

* `thread` es un puntero a una variable `pthread_t`.
* `attr` son los atributos del _thread_ dentro del proceso, en caso sea `NULL`, se emplearán los atributos por defecto.
* `start_routine` es un puntero a una función que devuelve un `void*` y su argumento es un `void*`.
* `arg` es un `void*` y se emplea para pasar argumentos a `start_routine`.

El ejemplo quedaría de la siguiente forma:

```c
#include <stdio.h>
#include <unistd.h>
#include <pthread.h>

void *fun1(void *arg)
{
    int i = 0;
    while (1)
    {
        sleep(1);
        printf("fun1 iteración %d\n", i);
        i++;
    }

    return NULL;
}

void fun2()
{
    int i = 0;
    while (1)
    {
        sleep(2);
        printf("fun2 iteración %d\n", i);
        i++;
    }
}

int main()
{
    pthread_t pth;

    pthread_create(&pth, NULL, fun1, NULL);

    fun2();
    return 0;
}
```
Note que se ha agregado la cabecera `pthread.h` y que `fun1` ha sido modificada para que se ajuste al prototipo de `pthread_create`. Para crear el ejecutable deberá pasar la opción `pthread` al momento de la compilación, de la siguiente forma:

```shell
gcc ejemplo_pthread.c -pthread -o ejemplo_pthread
```

2. `pthread_self` 

Devuelve el `ID` del _thread_. Por lo general, se emplea dentro de la función que se pasa al _thread_ durante su creación. Al modificar el ejemplo para que `fun1` indique el `ID` del _thread_ en cada iteración queda de la siguiente manera:

```c
#include <stdio.h>
#include <unistd.h>
#include <pthread.h>

void *fun1(void *arg)
{
    int i = 0;
    while (1)
    {
        sleep(1);
        printf("Saludos del pthread %lu en su iteración %d\n", pthread_self(), i);
        i++;
    }

    return NULL;
}

void fun2()
{
    int i = 0;
    while (1)
    {
        sleep(2);
        printf("fun2 iteración %d\n", i);
        i++;
    }
}

int main()
{
    pthread_t pth;

    pthread_create(&pth, NULL, fun1, NULL);

    fun2();
    return 0;
}
```
Las reglas de compilación para crear el ejecutable no cambian.

3. `pthread_exit`

Esta función se emplea para terminar la ejecución de la función asociada a determinado _thread_. Su argumento está relacionado con el función `pthread_join`.

```c
void pthread_exit(void *value_ptr)
```
Donde:

* `value_ptr` es el un puntero asociado al valor que se espera devuelva la función que ejecuta el _thread_.

4. `pthread_join` 

Esta función hace que tengamos que esperar hasta que el _thread_ indicado termine su actividad, en caso exitoso devuelve `0`. El ejemplo se modificará para que las funciones se detengan cuando los contadores cumplan determinada condición, en lugar de operar de forma permanente.

```c
#include <stdio.h>
#include <unistd.h>
#include <pthread.h>

void *fun1(void *arg)
{
    int i = 0;
    while (i < 10)
    {
        sleep(1);
        printf("Saludos del pthread %lu en su iteración %d\n", pthread_self(), i);
        i++;
    }

    return NULL;
}

void fun2()
{
    int i = 0;
    while (i < 2)
    {
        sleep(2);
        printf("fun2 iteración %d\n", i);
        i++;
    }
}

int main()
{
    pthread_t pth;

    pthread_create(&pth, NULL, fun1, NULL);

    fun2();
    return 0;
}
```

Si usted compila y ejecuta el programa, notará que el programa termina su ejecución antes que `fun1` termine de hacer su trabajo. Esto ocurre, porque el programa principal termina luego de que `fun2` termina su trabajo. Para evitar eso se emplea la función `pthread_join`.

```c
int pthread_join(pthread_t thread, void **value_ptr)
```

Donde:

* `thread` es el _thread_ que se desea esperar.
* `value_ptr` es el valor que se pasó por referencia a la función `pthread_exit` y que se usa para devolver valores desde la función que ejecuta el _thread_.

El ejemplo queda de la siguiente forma:

```c
#include <stdio.h>
#include <unistd.h>
#include <pthread.h>

void *fun1(void *arg)
{
    int i = 0;
    while (i < 10)
    {
        sleep(1);
        printf("Saludos del pthread %lu en su iteración %d\n", pthread_self(), i);
        i++;
    }

    return NULL;
}

void fun2()
{
    int i = 0;
    while (i < 2)
    {
        sleep(2);
        printf("fun2 iteración %d\n", i);
        i++;
    }
}

int main()
{
    pthread_t pth;

    pthread_create(&pth, NULL, fun1, NULL);

    fun2();

    pthread_join(pth, NULL);

    return 0;
}
```
Con esta ligera modificación, luego de compilar y ejecutar el programa, usted debería observar que ahora las dos tareas se ejecutan hasta el final. Las reglas de compilación para crear el ejecutable son las mismas.

# Ejemplo

Multiplicación matriz-matriz con 4 _threads_.

```c
#include <stdlib.h>

#define NTHREADS 4

typedef struct matrix_t
{
    size_t m_rows;
    size_t m_cols;
    double *m_data;
} matrix_t;

matrix_t *matrix_t_alloc(size_t rows, size_t cols);
void matrix_t_init(matrix_t *matrix, size_t rows, size_t cols);
void matrix_t_clear(matrix_t *matrix);
void matrix_t_free(matrix_t *matrix);

double matrix_t_get(matrix_t const *matrix, size_t x, size_t y);
void matrix_t_set(matrix_t *matrix, size_t x, size_t y, double value);
matrix_t *matrix_t_copy(matrix_t const *matrix);

matrix_t *matrix_t_multiply(matrix_t const *matrix1, matrix_t const *matrix2);
matrix_t *matrix_t_multiply_parallel(matrix_t const *matrix1, matrix_t const *matrix2);
void matrix_t_print(matrix_t const *matrix);

#include <stdlib.h>
#include <string.h>

static size_t data_index(matrix_t const *matrix, size_t x, size_t y)
{
    return y * matrix->m_cols + x;
}

matrix_t *matrix_t_alloc(size_t rows, size_t cols)
{
    matrix_t *const m = malloc(sizeof *m);
    if (!m)
    {
        return m;
    }
    matrix_t_init(m, rows, cols);
    if (!m->m_data)
    {
        free(m);
        return NULL;
    }
    return m;
}

void matrix_t_init(matrix_t *matrix, size_t rows, size_t cols)
{
    matrix->m_data = malloc(sizeof *matrix->m_data * rows * cols);
    if (matrix->m_data)
    {
        matrix->m_rows = rows;
        matrix->m_cols = cols;
    }
    else
    {
        matrix->m_rows = 0;
        matrix->m_cols = 0;
    }
}

void matrix_t_clear(matrix_t *matrix)
{
    free(matrix->m_data);
    matrix->m_rows = 0;
    matrix->m_cols = 0;
}

void matrix_t_free(matrix_t *matrix)
{
    matrix_t_clear(matrix);
    free(matrix);
}

double matrix_t_get(matrix_t const *matrix, size_t x, size_t y)
{
    return matrix->m_data[data_index(matrix, x, y)];
}

void matrix_t_set(matrix_t *matrix, size_t x, size_t y, double value)
{
    matrix->m_data[data_index(matrix, x, y)] = value;
}

matrix_t *matrix_t_copy(matrix_t const *matrix)
{
    size_t data_len = sizeof *matrix->m_data * matrix->m_rows * matrix->m_cols;
    matrix_t *copy = matrix_t_alloc(matrix->m_rows, matrix->m_cols);
    if (copy)
    {
        memcpy(copy->m_data, matrix->m_data, data_len);
    }
    return copy;
}

//matrix_algorithm.c

#include <stdio.h>
#include <pthread.h>
#include <unistd.h>

static size_t max_size_t(size_t x, size_t y)
{
    return x > y ? x : y;
}
static size_t min_size_t(size_t x, size_t y)
{
    return x < y ? x : y;
}

matrix_t *matrix_t_multiply(matrix_t const *matrix1, matrix_t const *matrix2)
{
    if (!matrix1 || !matrix2)
    {
        return NULL;
    }

    if (!matrix1->m_data || !matrix2->m_data)
    {
        return NULL;
    }

    if (matrix1->m_cols != matrix2->m_rows)
    {
        return NULL;
    }

    matrix_t *const result = matrix_t_alloc(matrix1->m_rows, matrix2->m_cols);

    for (size_t y = 0; y != matrix1->m_rows; ++y)
    {
        for (size_t x = 0; x != matrix2->m_cols; ++x)
        {
            double sum = 0.0;

            for (size_t i = 0; i != matrix1->m_cols; ++i)
            {
                sum += matrix_t_get(matrix1, i, y) *
                       matrix_t_get(matrix2, x, i);
            }

            matrix_t_set(result, x, y, sum);
        }
    }

    return result;
}

static const size_t MINIMUM_THREAD_LOAD = 10 * 1000;

typedef struct thread_info
{
    matrix_t const *left_matrix;
    matrix_t const *right_matrix;
    matrix_t *result_matrix;
    size_t start_row;
    size_t rows;
    pthread_t thread;
} thread_info;

static void *thread_func(void *arg)
{
    thread_info *const info = arg;

    for (size_t y = info->start_row; y < info->start_row + info->rows; ++y)
    {
        for (size_t x = 0; x < info->right_matrix->m_cols; ++x)
        {
            double sum = 0.0;

            for (size_t i = 0; i < info->left_matrix->m_cols; ++i)
            {
                sum += matrix_t_get(info->left_matrix, i, y) * matrix_t_get(info->right_matrix, x, i);
            }

            matrix_t_set(info->result_matrix, x, y, sum);
        }
    }

    return NULL;
}

matrix_t *matrix_t_multiply_parallel(matrix_t const *left_matrix, matrix_t const *right_matrix)
{
    size_t const work_load = left_matrix->m_rows * right_matrix->m_cols * right_matrix->m_rows;

    size_t num_threads = (size_t)NTHREADS;
    num_threads = min_size_t(num_threads, work_load / MINIMUM_THREAD_LOAD);
    num_threads = min_size_t(num_threads, left_matrix->m_rows);
    num_threads = max_size_t(num_threads, 1);

    if (num_threads == 1)
    {
        return matrix_t_multiply(left_matrix, right_matrix);
    }

    matrix_t *const result_matrix = matrix_t_alloc(left_matrix->m_rows, right_matrix->m_cols);
    if (!result_matrix)
    {
        return NULL;
    }

    thread_info *threads = calloc(num_threads, sizeof *threads);
    if (!threads)
    {
        matrix_t_free(result_matrix);
        return NULL;
    }

    const size_t basic_rows_per_thread = left_matrix->m_rows / num_threads;
    for (size_t i = 0, rows_reserved = 0; i != num_threads; i++, rows_reserved += basic_rows_per_thread)
    {
        threads[i].left_matrix = left_matrix;
        threads[i].right_matrix = right_matrix;
        threads[i].result_matrix = result_matrix;
        threads[i].rows = basic_rows_per_thread;
        threads[i].start_row = rows_reserved;
    }

    threads[num_threads - 1].rows += left_matrix->m_rows % basic_rows_per_thread;

    /* block 0 will be run in this thread */
    for (size_t i = 1; i < num_threads; ++i)
    {
        pthread_create(&threads[i].thread, NULL, thread_func, (void *)&threads[i]);
    }

    thread_func((void *)&threads[0]);

    for (size_t i = 1; i < num_threads; ++i)
    {
        pthread_join(threads[i].thread, NULL);
    }

    free(threads);

    return result_matrix;
}

void matrix_t_print(matrix_t const *matrix)
{
    for (size_t y = 0; y < matrix->m_rows; ++y)
    {
        for (size_t x = 0; x < matrix->m_cols; ++x)
        {
            printf("%f ", matrix_t_get(matrix, x, y));
        }

        puts("");
    }
}

#include <stdio.h>
#include <stdlib.h>
#include <sys/time.h>
#include <time.h>
#include <unistd.h>

static matrix_t *create_random_matrix(size_t rows, size_t cols)
{
    matrix_t *m = malloc(sizeof(*m));
    matrix_t_init(m, rows, cols);

    for (size_t x = 0; x < cols; ++x)
    {
        for (size_t y = 0; y < rows; ++y)
        {
            matrix_t_set(m, x, y, ((double)rand()) / RAND_MAX);
        }
    }

    return m;
}

static long get_milliseconds_difference(struct timeval *a, struct timeval *b)
{
    return (a->tv_sec - b->tv_sec) * 1000 + (a->tv_usec - b->tv_usec) / 1000;
}

static int matrix_equals(matrix_t const *a, matrix_t const *b)
{
    if (!a || !b)
    {
        /* treat NULL like NaN, not equal to itself */
        return !b;
    }

    if (a->m_cols != b->m_cols || a->m_rows != b->m_rows)
    {
        return 0;
    }

    for (size_t y = 0; y < a->m_rows; ++y)
    {
        for (size_t x = 0; x < a->m_cols; ++x)
        {
            if (matrix_t_get(a, x, y) != matrix_t_get(b, x, y))
            {
                return 0;
            }
        }
    }

    return 1;
}

int main()
{
    struct timeval start_time, end_time;

    unsigned int seed = (unsigned int)time(NULL);
    srand(seed);
    printf("Semilla aleatoria = %u\n", seed);

    matrix_t *a = create_random_matrix(1000, 1000);
    matrix_t *b = matrix_t_copy(a);
    if (!a || !b)
        return EXIT_FAILURE;

    gettimeofday(&start_time, NULL);
    matrix_t *ab1 = matrix_t_multiply(a, b);
    gettimeofday(&end_time, NULL);

    if (!ab1)
        return EXIT_FAILURE;

    printf("multiplicación con un solo thread en %ld milisegundos.\n", get_milliseconds_difference(&end_time, &start_time));

    gettimeofday(&start_time, NULL);
    matrix_t *ab2 = matrix_t_multiply_parallel(a, b);
    gettimeofday(&end_time, NULL);

    if (!ab2)
        return EXIT_FAILURE;

    printf("multiplicación con %d-threads en %ld milisegundos.\n", NTHREADS, get_milliseconds_difference(&end_time, &start_time));

    printf("Las matrices son iguales: %d\n", matrix_equals(ab1, ab2));

    matrix_t_free(a);
    matrix_t_free(b);
    matrix_t_free(ab1);
    matrix_t_free(ab2);

    return 0;
}

```

