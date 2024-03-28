Nota: Para este capítulo, debe tener en claro los conceptos de [Lenguaje Ensamblador](Lenguaje-ensamblador),[Punto Flotante](Punto-Flotante) y [Convención de llamadas a función en 64 bits](Convenciones-de-llamadas-a-función-en-64-bits)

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
En el código presentado, se tienen 4 argumentos de entrada. Por [convención de llamadas](Convenciones-de-llamadas-a-función-en-64-bits), se sabe que el valor del puntero de a será enviado al registro rdi, el valor de b a rsi, el valor del puntero de c a rdx y el valor de N a rcx. Además, se sabe que la función de código es multiplicar todos los elementos del arreglo a por el valor de b y almacenarlo en el arreglo c. Si bien, esta función por si sola, no tiene ninguna acción si es que no es invocada, sí es posible generar su descomposición en lenguaje ensamblador. Una vez creada la función en un archivo en c, es de interés crear el archivo que permita un desensamblaje de la función. Para ello, se escogerá la bandera de optimización `-Os` ya que es la que genera menos espacio en términos de código. La línea de ejecución para realizarlo es el siguiente:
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
El resultado de dicho código será el siguiente:
```text
Disassembly of section .text:

0000000000000000 <int_sum>:
   0:	f3 0f 1e fa          	endbr64 
   4:	31 c0                	xor    eax,eax
   6:	39 c1                	cmp    ecx,eax
   8:	7e 11                	jle    1b <int_sum+0x1b>
   a:	44 8b 04 87          	mov    r8d,DWORD PTR [rdi+rax*4]
   e:	44 0f af c6          	imul   r8d,esi
  12:	44 89 04 82          	mov    DWORD PTR [rdx+rax*4],r8d
  16:	48 ff c0             	inc    rax
  19:	eb eb                	jmp    6 <int_sum+0x6>
  1b:	c3                   	ret
```

