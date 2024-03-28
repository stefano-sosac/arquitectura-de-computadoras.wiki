Nota: Para este capítulo, debe tener en claro los conceptos de [Lenguaje Ensamblador](Lenguaje-ensamblador), [Punto Flotante](Punto-Flotante) y [Convención de llamadas a función en 64 bits](Convenciones-de-llamadas-a-función-en-64-bits)

Los códigos en C son compilados a través de GCC. Este compilador nos permite generar diferentes niveles de optimización a tarvés de las banderas de optimización. En este capítulo, incluiremos algunas banderas que podrían ser de interés del lector; sin embargo, si es de su interés, puede encontrar la lista completa de optimizadores [aquí](https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html).

Analizemos el código en C que tiene por nombre mul_esc_vec.c:

```c
void int_sum(int *a, int b, int *c, int N){
    for (int i = 0; i<N;i++)
    {
        c[i] = b*a[i];
    }    
}
```
En el código proporcionado, se especifican cuatro argumentos de entrada. El propósito de la función es multiplicar cada elemento del arreglo a por el valor de b y almacenar el resultado en el arreglo c. Aunque esta función, por sí misma, no realiza ninguna operación a menos que sea invocada, es posible proceder a su descomposición en lenguaje ensamblador. Tras definir la función en un archivo de C, surge el interés por crear un archivo que facilite su desensamblaje. Para este fin, se selecciona la bandera de optimización `-Os`, ya que produce el código más compacto. El comando para llevar a cabo esta operación es el siguiente:
```bash
gcc -Os -c mul_esc_vec.c -o mul_esc_vec.o
```
Es importante recalcar que GCC tiene la capacidad de no solo generar archivos ejecutables sino también archivos `object file`. Es por ese motivo que se agrega el flag `-c`

Posteriormenete, se utilizará la función `objdump` para ver las instrucciones asociadas al `object file` considerando las siguientes opciones y banderas:

*   `-M intel` para que use sintaxis de intel
*   `-j .text` para que solo muestre el segmento de código
*   `-D` para que muestre el disassembly

```bash
objdump -M intel -j .text -D mul_esc_vec.o
```
El resultado será el siguiente:
```text
Disassembly of section .text:

0000000000000000 <mul_esc_vec>:
   0:	f3 0f 1e fa          	endbr64 
   4:	31 c0                	xor    eax,eax
   6:	39 c1                	cmp    ecx,eax
   8:	7e 11                	jle    1b <mul_esc_vec+0x1b>
   a:	44 8b 04 87          	mov    r8d,DWORD PTR [rdi+rax*4]
   e:	44 0f af c6          	imul   r8d,esi
  12:	44 89 04 82          	mov    DWORD PTR [rdx+rax*4],r8d
  16:	48 ff c0             	inc    rax
  19:	eb eb                	jmp    6 <mul_esc_vec+0x6>
  1b:	c3                   	ret
```

Para analizar este ejemplo, se detallará línea por línea las acciones tomadas por el procesador. 

* Línea 0x0 (endbr64): es una medida de seguridad en sistemas de 64 bits, parte de Intel Control-flow Enforcement Technology (CET), que previene ataques manipulando el flujo de control del programa. Actúa como un marcador para transiciones de control de flujo indirecto, asegurando que los saltos se realicen solo a puntos autorizados, ayudando a mitigar vulnerabilidades y ataques de explotación. 

* Línea 0x4 (xor eax, eax): eax = eax xor eax = 0
A partir de este punto, es importante relacionar el código con la [convención de llamadas](Convenciones-de-llamadas-a-función-en-64-bits). En nuestro ejemplo, se establece que el valor del puntero `a` se almacena en el registro `rdi`, el valor de `b` en `rsi`, el valor del puntero `c` en `rdx` y el valor de `N` en `rcx`.
* Línea 0x6 (cmp ecx,eax): Se compara el valor de N con 0. Esto debido a que si no hay elementos en el arreglo simplemente se debe acabar el programa en la siguiente línea. De lo contrario, se procede a la iteración de ir elemento por elemento del arreglo `a` y multiplicarlo por la constance en `b` y almacenarlo en cada posición de `c`.

* Línea 0x8 (jle 1b): Jump lower or equal. Saltará a la dirección 0x1b si es que ecx (que contiene el valor de N) es menor o igual que eax (que contiene 0)
* Línea 0xa (mov r8d,DWORD PTR [rdi+rax*4]): En caso el contador de programa se encuentre en esta línea, se buscarán los 4 bytes que hay desde la dirección de memoria [rdi+4*rax]. Recordar que rdi contiene el puntero a `a`; por tanto, esta instrucción busca mover los valores del arreglo `a` al registro de 4 bytes r8d conforme rax aumente su valor de uno en uno.

* Línea 0xe (imul r8d,esi): Dado que r8d contiene un elemento del arreglo a y esi el valor de b, esta instrucción simplemente realiza la multiplicación entre los elementos. Es importante aclarar que si bien la convención de llamadas menciona que rsi tiene el valor de `b`, esta variable fue declarada como entera (4 bytes) y, por tanto, entra exactamente en la parte menos significativa de rsi ( esi).

* Línea 0x12 (mov DWORD PTR [rdx+rax*4],r8d): Esta instrucción migra el valor de la multiplicación previamente calculada en el espacio correspondiente que hace referencia al arreglo representado por `c`.

* Línea 0x16 (inc rax): Incrementa el registro rax en 1. Esto debido a que en las líneas 0xa y 0x12 se tiene la operación 4*rax. La razón de ello es que al ser arreglos de enteros, la posición de memoria debe ir de 4 en 4 para tomar el valor de todos los bytes que hacen un elemento entero.

* Línea 0x19 (jmp 6): La ejecución de esta instrucción implica un salto directo a la línea 6 la cual hace referencia a la comparación de eax y ecx en donde se busca evaluar si eax ya alcanzó el valor de N.

* Línea 0x1b (ret): Implica el retorno a la función principal.

Aclaraciones:
* En la línea 0x8, la instrucción completa dice `jle 1b <mul_esc_vec+0x1b>`. Lo que se encuentra entre < > implica el desplazamiento (offset) existente a partir de lo asignado por la etiqueta mul_esc_vec y su lugar en la RAM. Lo mismo para la línea 0x19.
* Los números hexadecimales que se encuentran entre la línea del código y la instrucción (e.g f3 0f 1e fa para endbr64) son los opcode de cada instrucción.

Para fines comparativos, se realizará la comparativa con el código generado por la bandera de optimización `-O1`
```bash
gcc -O1 -c mul_esc_vec.c -o mul_esc_vec.o
objdump -M intel -j .text -D mul_esc_vec.o
```
```text
Disassembly of section .text:

0000000000000000 <mul_esc_vec>:
   0:	f3 0f 1e fa          	endbr64 
   4:	85 c9                	test   ecx,ecx
   6:	7e 1c                	jle    24 <int_sum+0x24>
   8:	89 c9                	mov    ecx,ecx
   a:	b8 00 00 00 00       	mov    eax,0x0
   f:	41 89 f0             	mov    r8d,esi
  12:	44 0f af 04 87       	imul   r8d,DWORD PTR [rdi+rax*4]
  17:	44 89 04 82          	mov    DWORD PTR [rdx+rax*4],r8d
  1b:	48 83 c0 01          	add    rax,0x1
  1f:	48 39 c8             	cmp    rax,rcx
  22:	75 eb                	jne    f <int_sum+0xf>
  24:	c3                   	ret   
```