Nota: Para este capítulo, debe tener en claro los conceptos de [Lenguaje Ensamblador](Lenguaje-ensamblador),[Punto Flotante](Punto-Flotante) y [Convención de llamadas a función en 64 bits](Convenciones-de-llamadas-a-función-en-64-bits)

Los códigos en C son compilados a través de GCC. Este compilador nos permite generar diferentes niveles de optimización a tarvés de las banderas de optimización. En este capítulo, incluiremos algunas banderas que podrían ser de interés del lector; sin embargo, la lista completa las puede encontrar [aquí](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html).

Analizemos el siguiente código:

```c
void int_sum(int *a, int b, int *c, int N){
    for (int i = 0; i<N;i++)
    {
        c[i] = b*a[i];
    }    
}
```
