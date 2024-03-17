# Un ciclo de reloj
<div style="text-align: center;">
    <img src="https://github.com/stefano-sosac/arquitectura-de-computadoras/assets/25858803/1116d152-959a-465a-ae87-a6b849eb6b16" width="400">
</div>

Un oscilador de cristal crea una señal de reloj estable y periódica utilizada para sincronizar operaciones del procesador. Cada periodo generado se considera un ciclo de reloj. La velocidad a la que un reloj oscila se mide en hertz (Hz). Actualmente, los procesadores suelen oscilar en el rango de los gigahertz (GHz).

# Ciclos por instrucción (CPI)
Toda instrucción ejecutada por un computador toma una determinada cantidad de ciclos de reloj. La cantidad de ciclos dependerá del tipo de la arquitectura y del tipo de operación que se realice. 
Una de las primeras alternativas para saber cuánto tiempo toma un programa es hallando la cantidad de ciclos por instrucción. Para programas que incluyen un conjunto amplio de instrucciones, se suele utilizar la métrica del CPI promedio. Este valor se calcula de la siguiente manera:

![image](https://github.com/stefano-sosac/arquitectura-de-computadoras/assets/25858803/da78b47b-6af5-4c90-92ef-cad1168d99e0)
En la ecuación, el $CPI_i$ es el CPI correspondiente a la instrucción i-ésima mientras que $I_i$ es la cantidad de instrucciones i-ésimas. Finalmente, $I_t$ es la cantidad de instrucciones totales