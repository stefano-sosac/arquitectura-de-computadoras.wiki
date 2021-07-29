# Contenidos
* ## [Formato de un código ensamblador](#formato-de-un-código-ensamblador-1)
  * [Comentarios](#comentarios)
  * [Valores numéricos](#valores-numéricos)
  * [Definiciones](#definiciones)
  * [Sección .data](#sección-data)
  * [Sección .bss](#sección-bss)
  * [Sección .text](#sección-text)
* ## [Registros](#registros)
  * [Registro de banderas](#registros-de-banderas)
* ## [Modos de direccionamiento](#modos-de-direccionamiento-1)
* ## [Llamadas al Sistema](#llamadas-al-sistema-1)
* ## [Conjunto de Instrucciones](#conjunto-de-instrucciones-1)
  * [Instrucciones para mover datos](#instrucciones-para-mover-datos)
  * [Instrucciones aritméticas](#instrucciones-aritméticas)
  * [Instrucciones lógicas](#instrucciones-lógicas)
  * [Instrucciones de control](#instrucciones-de-control)
  * Etiquetas
  * Saltos sin condición
  * Saltos con condición
  * Iteraciones
* ## [Ejemplos](#ejemplos-1)

# Formato de un código ensamblador

Los requerimientos de formato son específicos al ensamblador que se emplee, en el caso específico del curso se empleará _nasm_ y el **ensamblador de intel**. En caso se emplee otro ensamblador, el formato puede presentar ligeras variantes.

Un programa completo en ensamblador consiste de varias partes, pero por lo general presenta las tres siguientes:

* Sección `.data` donde los datos iniciales son declarados y definidos.
* Sección `.bss` donde se declaran y definen variables sin valor inicial.
* Sección `.text` donde se colocan las instrucciones del código.

## Comentarios

Se emplea punto y coma `(;)` para indicar el inicio del comentario. Los comentarios se pueden colocar en cualquier lugar del código. Todo caracter colocado luego del `;` será ignorado por el ensamblador y considerado como comentario.

## Valores Numéricos

Los valores numéricos pueden ser especificados en formato decimal, octal o hexadecimal. En _nasm_, por defecto, se emplea la base decimal. Si se desea emplear la base octal, se deberá  indicar una `q` al final del número, y si se desea emplear la base hexadecimal, el número deberá ser precedido por un `0x`.

## Definiciones

El valor de una definición no puede variar durante la ejecución del programa. Estas son substituidas por sus valores definidos durante el proceso de ensamblaje. Debido a esto, a las definiciones no se les asigna una dirección de memoria. Esto les da mayor flexibilidad en su uso debido a que no se les asigna un tipo de dato específico. Para realizar una definición se emplea la directiva `.equ`.

## Sección .data

En esta sección se ubican las variables y constantes. Los nombres deben empezar con letras, y al momento de ser declaradas se debe indicar su nombre, tipo de dato y valor inicial.

Los tipos de datos que soporta _nasm_ son los siguientes:

| Declaración |          Significado         |
|:-----------:|:----------------------------:|
|      db     |      Variable de 8 bits      |
|      dw     |      Variable de 16 bits     |
|      dd     |      Variable de 32 bits     |
|      dq     |      Variable de 64 bits     |
|     ddq     | Variable entera de 128 bits  |
|      dt     |  Variable float de 128 bits  |

## Sección .bss

En esta sección se ubican las variables que no tienen valores iniciales. En su declaración se aplican las mismas reglas que en la sección `.data`.

| Declaración |      Significado      |
|:-----------:|:---------------------:|
|     resb    |   Variable de 8 bits  |
|     resw    |  Variable de 16 bits  |
|     resd    |  Variable de 32 bits  |
|     resq    |  Variable de 64 bits  |
|    resdq    | Variable de 128 bits  |

## Sección .text

En esta sección se especifican las instrucciones, solo debe haber una por línea, y debe  incluir los operandos requeridos. Se deberán incluir algunas etiquetas que definan al programa inicial. Por ejemplo, asumiendo un programa básico que emplea  al enlazador `ld`, se deberá incluir la siguiente expresión:

```asm
section .text
    global _start
_start
```

# Registros

La memoria de un ordenador es esencialmente un arreglo de bytes que el software emplea para instrucciones y datos. Los registros son un tipo especial de memoria que permiten al CPU accesar a datos de forma muy rápida. Los CPUs x86-64 tienen 16 registros de propósito general de 64 bits y 16 registros especiales para datos en coma flotante. Esto último pueden ser de 128 a 256 bits dependiendo del modelo del CPU y permiten operar múltiples valores enteros o en coma flotante.

La lista de registros que se pueden emplear es la siguiente:

| 64-bits | 32-bits | 16-bits | 8-bits |    Significado    |
|:-------:|:-------:|:-------:|:------:|:-----------------:|
|   rax   |   eax   |    ax   |   al   |     Acumulador    |
|   rbx   |   ebx   |    bx   |   bl   |        Base       |
|   rcx   |   ecx   |    cx   |   cl   |      Contador     |
|   rdx   |   edx   |    dx   |   dl   |       Datos       |
|   rsi   |   esi   |    si   |   sil  |    Source Index   |
|   rdi   |   edi   |    di   |   dil  | Destination Index |
|   rbp   |   ebp   |    bp   |   bpl  |    Base Pointer   |
|   rsp   |   esp   |    sp   |   spl  |   Stack Pointer   |
|    r8   |   r8d   |   r8w   |   r8b  | Propósito General |

La tabla se puede extender con los registros de propósito general que faltan, y van desde r9 hasta r15 que tienen las mismas características que r8.

## Registros de banderas

El registro de banderas se llama `rflags` y es de 64 bits, pero solo se emplean 32 bits, por lo que para referirse a este registro es suficiente con `eflags`. Adicionalmente, el registro de banderas no es usado directamente, sino que se emplean instrucciones condicionales las cuales internamente acceden al registro de banderas y emplean una o más estas.

La lista de banderas que se pueden emplear es la siguiente:

| Bandera |                          Descripción                          |
|:-------:|:-------------------------------------------------------------:|
|    CF   |                Carry Flag (Bandera de acarreo)                |
|    PF   |                Parity Flag (Bandera de paridad)               |
|    ZF   |                  Zero Flag (Bandera de cero)                  |
|    SF   |                  Sign Flag (Bandera de signo)                 |
|    OF   |              Overflow Flag (Bandera de desborde)              |
|    AF   |                Adjust Flag (Bandera de ajuste)                |
|    IF   | Interrupt Enable Flag (Bandera para habilitar interrupciones) |

# Modos de direccionamiento

Por su naturaleza CISC, los procesadores x86-64 admiten una variedad de modos de direccionamiento. Un modo de direccionamiento es una expresión que calcula una dirección en la memoria para leer o escribir. Estas expresiones se utilizan como origen o destino para una instrucción `mov` y otras instrucciones que acceden a la memoria. El siguiente código demuestra como escribir el valor inmediato `1` en varias ubicaciones de memoria en un ejemplo para cada uno de los modos de direccionamiento disponible:

```asm
    mov 0x604892,      1 ; modo directo (la dirección es un valor constante)
    mov [rax],         1 ; modo indirecto (la dirección está en un registro)
    mov [rbp-24],      1 ; modo indirecto con desplazamiento
    mov [rsp+8+4*rdi], 1 ; modo indirecto con desplazamiento y escalamiento
    mov [rsp+4*rdi],   1 ; modo indirecto con desplazamiento 0
    mov [8+4*rdi],     1 ; modo indirecto con base 8
    mov [rsp+8+rdi],   1 ; modo indirecto con escalamiento 1 
```

# Llamadas al sistema

Cuando un proceso corre en alguno de los sistemas operativos Linux, por lo general, se ejecuta en modo usuario, esto significa que el proceso está limitado a ejecutar solo un cierto grupo de instrucciones. El proceso puede mover datos entre registros dentro del programa, realizar operaciones aritmética, comparaciones, saltos, etc. pero, por ejemplo, operaciones de lectura y escritura no están permitidas.

Cuando un programa necesita hacer una operación de este tipo, se realiza una llamada al sistema. Una llamada al sistema es una llamada a función que cambia el CPU a modo _kernel_ y ejecuta una función que es parte del _kernel_. En este modo el CPU ya puede ejecutar instrucciones de lectura/escritura y entrada/salida. 

Los parámetros de las llamadas al sistema se indican en registros específicos, y estos varían dependiendo de la cantidad de bits y del _kernel_ del sistema operativo que se emplea. La siguiente tabla muestra los argumentos, y el registro asociado a cada uno:

| Registro |             Uso             |
|:--------:|:---------------------------:|
|    rax   | ID de la llamada al sistema |
|    rdi   |       Primer argumento      |
|    rsi   |      Segundo argumento      |
|    rdx   |       Tercer argumento      |
|    r10   |       Cuarto argumento      |
|    r8    |       Quinto argumento      |
|    r9    |       Sexto argumento       |

Dependiendo de la llamada al sistema que se está realizando la cantidad de parámetros variará; sin embargo, se debe tener en cuenta que el ID de la llamada al sistema siempre se deberá indicar.

Luego de que los parámetros estén fijos, se deberá ejecutar la instrucción `syscall`. Esta instrucción pondrá el programa en pausa, y le dará el control al sistema operativo, el cual ejecutará la llamada indicada en el registro `rax`.

# Conjunto de instrucciones

En esta sección se hará una presentación general y breve de las instrucciones que se emplearán para las sesiones de laboratorio.
Las instrucciones serán presentadas por funcionalidad y en el siguiente orden:

* Instrucciones para mover datos
* Instrucciones aritméticas
* Instrucciones lógicas
* Instrucciones de control

## Instrucciones para mover datos

## Instrucciones aritméticas

## Instrucciones lógicas

## Instrucciones de control

# Ejemplos
