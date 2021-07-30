# Contenido
* ## [El depurador de GNU](#el-depurador-de-gnu-1)
* ## [Primeros pasos con GDB](#primeros-pasos-con-gdb-1)
    * [Programa de ejemplo](#programa-de-ejemplo)
    * [Primeros comandos con GDB](#primeros-comandos-con-gdb)
    * [Comandos para seguimiento de registros](#comandos-para-seguimiento-de-registros)
    * [Comandos para seguimiento de memoria](#comandos-para-seguimiento-de-memoria)
    * [Ganchos](#ganchos)
    * [Comandos personalizados](#comandos-personalizados)
* ## [Programas con funciones](#programas-con-funciones-1)
* ## [Scripts](#scripts-1)

# El depurador de GNU

Depurar (_debug_) un programa con fallas (_bugs_) es el proceso de confirmar, sentencia por sentencia, que los supuestos que afirmamos que hace el programa se cumplen. Cuando se ubica la línea exacta de código en la cual esos supuestos no se cumplen, es cuando se afirma que se ha detectado la falla (_bug_).

GDB (_GNU Project debugger_) permite entender que es lo que sucede al interior de un programa cuando se está ejecutando, o analizar el estado del mismo cuando ocurre alguna falla. GDB puede realizar una serie de tareas que permiten la correcta depuración del código fuente. GDB puede realizar una serie de tareas que permiten la correcta depuración del código fuente. Entre ellas tenemos:

* Iniciar un programa especificando las condiciones que puedan afectar su funcionamiento.
* Detener el programa cuando alguna condición se cumpla.
* Examinar cuál es el estado de las variables cuando el programa se detiene.
* Experimentar con los errores para su correcta depuración.

GDB es la herramienta de depuración más empleada por los usuarios de distribuciones UNIX/LINUX. Por lo general, GDB viene instalado por defecto, pero en caso no sea así lo puede instalar ejecutando los siguientes comandos en un terminal:

```shell
sudo apt update
sudo apt install gdb
```

Se empleará GDB para realizar seguimiento de las variables locales, registros, y posiciones de memoria de interés de un programa en lenguaje ensamblador y C. [↑](#contenido)

# Primeros pasos con GDB

## Programa de ejemplo

Se hará una presentación general de los comandos que nos servirán para hacer un seguimiento del programa con el siguiente ejemplo: 

```asm
; para ensamblar:
; nasm -f elf64 -g ejemplo_gdb.asm -o ejemplo_gdb.o
; para enlazar:
; ld ejemplo_gdb.o -o ejemplo_gdb
        segment .data
a       dd      4   
b       dd      4.4 
c       dw      1,2 
e       db      "hola mundo",10,0
f       equ     $-e 

        segment .bss
g       resb    1   
h       resw    10  
i       resq    100 

        segment .text
        global _start

_start:
    
        mov     rax, 1
        mov     rdi, 1
        mov     rsi, e
        mov     rdx, f
        syscall
    
        mov     rax, 60
        mov     rdi, 0
        syscall
```

## Primeros comandos con GDB

Antes de ejecutar el depurador, debe estar seguro de que ha colocado la bandera `-g` en el momento de la compilación. A pesar de que se menciona en los comentarios del archivo, se le recuerda que debe ser de la siguiente manera:

```shell
nasm -f elf64 -g ejemplo_gdb.asm -o ejemplo_gdb.o
ld ejemplo_gdb.o -o ejemplo_gdb
```

Para correr el depurador con nuestro programa ejemplo deberá ejecutar el siguiente comando:

```shell
gdb ejemplo_gdb
```

Luego de ejecutar el comando anterior se debería observar una salidad **similar** a la siguiente:

```shell
GNU gdb (Ubuntu 8.1-0ubuntu3.2) 8.1.0.20180409-git
Copyright (C) 2018 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.  Type "show copying"
and "show warranty" for details.
This GDB was configured as "x86_64-linux-gnu".
Type "show configuration" for configuration details.
For bug reporting instructions, please see:
<http://www.gnu.org/software/gdb/bugs/>.
Find the GDB manual and other documentation resources online at:
<http://www.gnu.org/software/gdb/documentation/>.
For help, type "help".
Type "apropos word" to search for commands related to "word"...
Reading symbols from ejemplo_gdb...done.
(gdb) 
```

Dentro de GDB ya puede empezar a ejecutar comandos para la depuración.

* Para hacer seguimiento de los comandos ejecutados:

```shell
set trace-commands on
```

* Para guardar las salidas de los comandos ejecutados en un archivo de salida:

```shell
set logging file commands.txt
```

* Para empezar a guardar los resultados:

```shell
set logging on
```

* Para fijar un punto de quiebre en el código:

```shell
break _start
```
Esta sentencia, en general, debe indicar el comando `break` y la **etiqueta** en la que se desea hacer la pausa. Puede haber más de un _breakpoint_. También puede fijar un punto de quiebre indicando el número de línea. (En caso sea un programa en ensamblador, debe ser una línea del segmento `.text`)

Para fijar un punto de quiebre en la línea 23:

```shell
b 23
```

O para fijar un punto de quiebre en la línea 24:

```shell
b 24
```

* Para ver la información de los _breakpoints_:

```shell
info break
```

* Para borrar un _breakpoint_:

```shell
delete 2 3
```

Para este comando basta con indicar el número del _breakpoint_ luego de `delete`. Luego, podemos verificar que se han borrado volviendo a ejecutar el comando `info`.

* Para ejecutar el código:

```shell
run
```

Si se han fijado _breakpoints_ el programa se ejecutará hasta el primero de estos, en caso contrario ejecutará todo el programa.

* Para fijar la sintaxis del _dissassembly_:

```shell
set disassembly-flavor intel
```

* Para mostrar el _disassembly_:

```shell
disassemble
```

También puede usar la forma corta `disass`.

Este comando muestra el código ensamblado y su lugar en la memoria de cada instrucción. La flecha en la parte izquierda indica la instrucción en la que se encuentra y **aún no ha ejecutado**.

* Para mostrar variables:

```shell
info variables
```

* Para **ver** la siguiente instrucción:

```shell
x/i $pc
```

* Para **ejecutar** la siguiente instrucción:

```shell
nexti
```

También puede usar su forma corta `ni`. [↑](#contenido)

## Comandos para seguimiento de registros

* Para mostrar la información de los registros de propósito general:

```shell
info registers
```

También tiene una forma corta:

```shell
i r
```

* Para mostrar la información de un registro específico:

```shell
i r rax
```

También puede indicar una lista de registros:

```shell
i r rax rbx rcx
```

* Para mostrar la información de todos los registros:

```shell
i all-registers
```

* Para mostrar la información de los registros de la unidad SIMD:

```shell
p $xmm0
```

El mismo comando se puede usar para todos los registros de la unidad, desde `xmm0` hasta `xmm15`. Este comando será más útil cuando emplee operaciones en coma flotante. [↑](#contenido)

## Comandos para seguimiento de memoria

* Comando `print`:

El formato para el comando `print` es `print expression` o `print/format expression` donde _format_ es una letra que define el formato de las datos que se van a mostrar. Los formatos a elegir pueden ser algunos de los siguientes:

| Letra |     Formato    |
|:-----:|:--------------:|
|   d   |     decimal    |
|   x   |   hexadecimal  |
|   t   |     binario    |
|   u   |    sin signo   |
|   f   | punto flotante |
|   i   |   instrucción  |
|   c   |      char      |
|   s   |     string     |
|   a   |     address    |

Cuando emplea el comando `print` sobre una variable es recomendable indicar el tipo de dato adecuado para mostrar el resultado correcto. Por ejemplo:

```shell
print (char) a
```

* Comando `x`: 

El formato para el comando `x` es `x/CantFormTam direccion`  donde **Cant** es el número de elementos a examinar, **Form** es el formato, y **Tam** es el tamaño de cada posición de memoria. Los tamaños a elegir pueden ser algunos de los siguientes:

| Letra |  Tamaño  | Bytes |
|:-----:|:--------:|:-----:|
|   b   |   byte   |   1   |
|   h   | halfword |   2   |
|   w   |   word   |   4   |
|   g   |   giant  |   8   |

Por ejemplo:

```shell
x/s &e
```

Como ejercicio se le pide que examine e imprima otras variables del programa con los otros formatos y tamaños disponibles. [↑](#contenido)

## Ganchos

La herramienta gdb le permitirá crear ganchos o _hooks_, es así como le llaman a una secuencia de comandos que estarán enganchados al comando que se indica al momento de su definición. Los _hook_ pueden ser previos y posteriores al comando de interés.

Por ejemplo, para definir un _hook_ previo al comando `echo`:

```shell
define hook-echo
```

Debería observar una salida **similar** a la siguiente:

```shell
Type commands for definition of "hook-echo".
End with a line saying just "end".
>
```

Para el ejemplo vamos a incluir lo siguiente:

```shell
>echo <<<--- 
```

Y para terminar el _hook_:

```shell
>end
```

Para definir un _hook_ posterior al comando `echo`:

```shell
define hookpost-echo
```

Debería observar una salida **similar** a la siguiente:

```shell
Type commands for definition of "hookpost-echo".
End with a line saying just "end".
>
```

Para el ejemplo vamos a incluir lo siguiente:

```shell
>echo --->>>\n 
```

Y para terminar el _hook_:

```shell
>end
```

Para probar el gancho implementado:

```shell
echo Hola mundo
```

Debería observar el siguiente resultado:

```shell
<<<---Hola mundo--->>>
```

Queda como ejercicio para el lector hacer otros ejercicios similares. [↑](#contenido)

## Comandos personalizados

La herramienta también le permite crear comando personalizados. Por ejemplo, para crear un comando llamado `saludar` se emplea la palabra reservada `define`.

Desde GDB ejecute el siguiente comando:

```shell
define saludar
```

Debería observar una salida **similar** a la siguiente:

```shell
Type commands for definition of "saludar".
End with a line saying just "end".
>
```

Nuestro comando se limitará a decir `Hola`:

```shell
>printf "Hola\n"
```

Para terminar:

```shell
>end
```

Ahora ya puede ejecutar el siguiente comando:

```shell
saludar
```

Y observar la siguiente salida:

```shell
Hola
```

# Programas con funciones

# Scripts
