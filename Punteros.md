Un puntero se puede considerar una variable que almacena la dirección de memoria de otra variable. En C, la asignación de punteros se asigna de la siguiente manera:
```c
int var = 5;
int *ptr = &var;
```
Cuando se coloca int *ptr se está declarando un puntero a un entero; por lo tanto, &var debe brindar la dirección de memoria que se le asigna a ptr.  

# Punteros y Arreglos

Los conceptos de arreglos y punteros están directamente relacionados en C. El nombre de un arreglo es un puntero constante al primer elemento del arreglo.
```c
int arr[3] = {10, 20, 30};
int *ptr = arr;
```

# Punteros y Memoria Dinámica
La memoria dinámica hace uso de puntero para realizar la asignación dinámica de memoria.

