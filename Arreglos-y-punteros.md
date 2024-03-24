# Arreglos de una dimensión

Típicamente, los programas suelen utilizar datos del mismo tipo. Cuando la cantidad de variables que almacenan los datos es extensa, esta información se suele almacenar en una única representación que permite indexación para determinar el elemento de interés llamado arreglo. En el siguiente ejemplo, se muestra la declaración de un arreglo con un tamaño de 5 elementos de tipo entero (32 bits):

```c
int arreglo[5]
```

Cuando ya se conoce los valores iniciales de un arreglo, la inicialización se realiza directamente colocando los elementos del arreglo entre llaves. En el siguiente ejemplo se observa esta declaración para un arreglo que contiene los números 100, 200, 300, 400 y 500, los cuales serán del tipo int:
```c
int arreglo[5] = {100,200,300,400,500};
```