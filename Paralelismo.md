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
* Realizar cálculos con varios bits en simultáneo.
* Máximo valor para arquitecturas actuales → 64 bits.
2. Paralelismo por pipeline
* De 2 a 26 etapas. Dependiente de la arquitectura (RISC o CISC).
* Superpipelining → pipelines en paralelo.
* ¿Problemas? → dependencia de datos.
3. Paralelismo por múltiples unidades funcionales
* Diferentes unidades (e.g. ALU, FPU, unidades de salto, load/store) trabajando en paralelo.
* Procesadores superescalares y VLIW (Very Long Instruction Word) → restricciones según la dependencia de datos.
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

Las formas de paralelismo previamente mencionadas asumen un control de
flujo single sequential por el compilador. Esto determina el orden de
ejecución.
- Desde el punto de vista del programador tiene la ventaja de programación
secuencial y ejecución de instrucciones en paralelo.
- Límites alcanzados - Ley de Moore → incrementar el tamaño de la memoria
caché (más transistores en el integrado de Si)
- ¿Problema? Penalización por mayores tiempos de acceso.