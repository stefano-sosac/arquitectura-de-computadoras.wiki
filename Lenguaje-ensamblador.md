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
* ## [Modos de direccionamiento](#modos-de-direccionamiento)
* ## [Llamadas al Sistema](#llamadas-al-sistema-1)
* ## [Conjunto de Instrucciones](#conjunto-de-instrucciones-1)
  * Instrucciones para mover datos
  * Instrucciones aritméticas
  * Instrucciones lógicas
  * Instrucciones de control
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
# Llamadas al sistema
# Conjunto de instrucciones
# Ejemplos
