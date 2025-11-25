# Introducción
La programación paralela y el diseño de programas paralelos eficientes están bien establecidos en High Performance Computer (HPC) durante muchos
años. En las últimas décadas, la investigación en tecnologías de HW y SW en paralelo para HPC ha tenido grandes avances (e.g. NVIDIA CUDA). Las aplicaciones más comunes son simulaciones de condiciones ambientales para predicción del tiempo en función de complejas funciones matemáticas,
resolución de ecuaciones diferenciales en astronomía, secuenciamiento genómico, inteligencia artificial, simulación de choques en la industria
automotriz.

¿Por qué programación en paralelo?
Limitaciones de un solo procesador:
* Rendimiento
* Memoria
Problemas que se solucionan:
* Problemas con mayor cantidad de datos.
* Problemas que deben solucionarse en tiempos altamente restrictivos

# Arquitectura de procesadores - Tecnología
1. Paralelismo a nivel de bit
   - Realizar cálculos con varios bits en simultáneo.
   - Máximo valor para arquitecturas actuales → 64 bits.

2. Paralelismo por pipeline
   - De 2 a 26 etapas, dependiente de la arquitectura (RISC o CISC).
   - Superpipelining → pipelines más profundos y rápidos.
   - Problemas:
     - Dependencias de datos
     - Riesgos estructurales
     - Riesgos de control (saltos)

3. Paralelismo por múltiples unidades funcionales
   - Diferentes unidades trabajando en paralelo: ALU, FPU, unidades de salto, load/store.
   - Arquitecturas superescalares y VLIW (Very Long Instruction Word).
   - Restricciones: ILP disponible y dependencias de datos.
   - Emisión simple vs. emisión múltiple (1, 2, 3 o más instrucciones por ciclo).

4. Paralelismo por procesos o Thread Level Parallelism (TLP)
   - Ejecución simultánea de múltiples hilos o procesos independientes.
   - Hilos comparten memoria; procesos no.
   - Aprovecha múltiples núcleos y hardware multithreading (SMT / Hyperthreading).
   - Ventajas: tolera latencias largas.
   - Desventajas: sincronización, contención y overhead de comunicación.

5. Paralelismo por múltiples núcleos (CMP: Chip Multiprocessor)
   - Varios núcleos completos en un mismo chip.
   - Cada núcleo con su propio pipeline y unidades funcionales.
   - Permite verdadero paralelismo entre hilos.
   - Caches compartidas → coherencia con MESI/MOESI.
   - Escala bien cuando las tareas son independientes.

# Consideraciones
Las formas de paralelismo previamente mencionadas asumen un control de flujo single sequential por el compilador. Esto determina el orden de
ejecución.
- Desde el punto de vista del programador tiene la ventaja de programación secuencial y ejecución de instrucciones en paralelo.
- Límites alcanzados - Ley de Moore → incrementar el tamaño de la memoria caché (más transistores en el integrado de Si)
- ¿Problema? Penalización por mayores tiempos de acceso.

# Métricas para evaluar el nivel de paralelismo

## Ley de Amdalh

## Ley de Gustafson (Gustafson-Barsis)
- Nace como respuesta a la Ley de Amdahl.
- Su definición no está basada en el tiempo de ejecución sino en la cantidad de trabajo que se puede ahorrar ante el procesamiento paralelo.
- Esta ley postula que a medida que aumentamos el tamaño total de los problemas a resolver, se aprovecha de manera efectiva la computación paralela.
<img width="1177" height="226" alt="image" src="https://github.com/user-attachments/assets/c6eb16cd-8c3a-48e3-90b4-59f038182eb7" />
Figura: (Izquierda) Representación gráfica de la postulación de la Ley de Amdahl. (Derecha) Escalamiento siguiendo la Ley de Gustafson basado en la idea de E. Barsis at Sandia [1]


Scaled SUP = (Tiempo que toma el trabajo a realizar) / (Tiempo que toma el trabajo usando N procesadores)

Scaled SUP = (s + Np) / (s+p) = (s + Np) = Ns + N(1-s) + Np = N + (1-N)s


## Ley de Karp-Flat

- Es una métrica alternativa para medir el rendimiento de un algoritmo paralelo propuesto por Alan H. Karp y Horace P. Flatt
- Se introduce el concepto de “fracción serial determinada”, el cual es una medida de la fracción de la ejecución de un programa paralelo que es
inherentemente secuencial. Por tanto, no se calcula propiamente un SUP pero sí ayuda a entender la eficiencia del paralelismo en un programa.
- La diferencia con la ley de Amdahl es que Karp-Flatt reconoce que la fracción paralelizable no está libre de ser afectada por carga de trabajo y arquitectura del sistema. 

Ts: Tiempo sin mejora

Tm: Tiempo con mejora

SUP = Ts / Tm

Idealmente: SUP = N

En la práctica, sea f' la fracción serial: Tm = (f')(Ts) + (1-f') Ts / N

Por Amdahl: SUP = 1 / (f' + (1-f’) / N)

Despejando: f’ = (1 / SUP - 1 / N) / (1 - 1 / N)

A diferencia de las leyes anteriores, esta ley busca predecir la fracción serial efectiva, la cual incluye overhead, sincronización, comunicación, entre otros.

<!-- ## Isoeficiencia
- Esta métrica está propuesta para evaluar la escalabilidad de algoritmos paralelos.
- La idea es evaluar el aumento de tamaño del problema y el número de procesadores mientras se mantiene una eficiencia constante.
- Busca responder la pregunta ¿cuánto más necesito aumentar el tamaño del problema para mantener la misma eficiencia de un algoritmo paralelo?-->


# ¿Qué significa usar `multiprocessing` en Python?

`multiprocessing` es un módulo de Python que permite ejecutar varias funciones al mismo tiempo usando **procesos independientes**.  
Cada proceso tiene su propia memoria y puede ejecutarse en un **núcleo distinto del CPU**, logrando **paralelismo real**.

Cuando usamos `multiprocessing`:

- El programa principal crea **procesos hijos**.
- Cada proceso hijo ejecuta una función específica.
- Los procesos pueden ejecutarse **en paralelo**, aprovechando varios núcleos.
- Cada proceso tiene su **propio espacio de memoria**, separado del proceso padre.
- Para coordinar la ejecución, se usa:
  - `start()` → iniciar el proceso
  - `join()` → esperar a que termine
- No comparten variables por defecto, por lo que la comunicación debe hacerse mediante:
  - `Queue`
  - `Pipe`
  - `Value`
  - `Array`
  - `Manager()`

## ¿Por qué usar `multiprocessing`?

Se utiliza cuando necesitamos **acelerar tareas CPU-bound**, como:

- Cálculos matemáticos pesados  
- Procesamiento de imágenes o señales  
- Simulaciones numéricas  
- Algoritmos que consumen mucho CPU  

El módulo permite dividir el trabajo en partes y ejecutarlas en paralelo, reduciendo significativamente el tiempo de ejecución cuando hay varios núcleos disponibles.

## Ejemplo mínimo

```python
import multiprocessing as mp

def worker(n):
    print(f"Proceso ejecutando tarea {n}")

if __name__ == "__main__":
    p = mp.Process(target=worker, args=(5,))
    p.start()
    p.join()
