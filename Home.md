# Organización y Arquitectura de Computadoras

Bienvenidos al curso IEE240, curso dictado a la especialidad de Ing. Informática en la Pontificia Universidad Católica del Perú. El material desarrollado en esta Wiki debe estudiarse previo a las sesiones de laboratorio programadas en el semestre académico. Se recomienda revisar constantemente el contenido ya que las páginas presentadas se encuentran en constante revisión, actualización y mejora. 

Cualquier comentario respecto al material presentado, enviar correo a:
* Gabriel Jiménez Garay (alexandro.jimenezg@pucp.edu.pe)
* Stefano Sosa Cordova (stefano.sosac@pucp.edu.pe)

# Material de estudio recomendado

* Ira Pohl, *A Book on C: Programming in C.*
* David Patterson & John Hennessy, *Computer organization and design MIPS edition. The Hardware/Software interface.* 5ta (o 6ta) edición. 

## Material adicional sobre Python
La lectura de los siguientes apuntes servirá como material auxiliar para aprender a medir tiempos de ejecución de las funciones implementadas en los laboratorios del curso:
* [python-ctypes](https://nbviewer.jupyter.org/github/stefano-andre/sobre-python/blob/main/python-ctypes.ipynb)
* [python-timing](https://nbviewer.jupyter.org/github/stefano-andre/sobre-python/blob/main/python-timing.ipynb)

Las instrucciones de uso las puede encontrar en [este repositorio](https://github.com/stefano-andre/sobre-python). En caso de duda comunicarse con Stefano Sosa (stefano.sosac@pucp.edu.pe).

# Configuración de HW (semestre 2021-2)

> **NOTA: Leer la página de esta wiki respecto a [VMs](vms)**

* [VirtualBox](https://www.virtualbox.org/wiki/Downloads)
* Ubuntu 20.04 LTS.
* Número de núcleos: 4 de preferencia, 2 mínimo. 
* Capacidad de memoria RAM: 2GB mínimo. 
* [Tutorial de instalación](https://www.toptechskills.com/linux-tutorials-courses/how-to-install-ubuntu-1804-bionic-virtualbox/)

# Sesiones de laboratorio (semestre 2021-2)

> **NOTA: en todos los laboratorios se utilizará la depuración utilizando [GDB](Depuración-de-programas).**

| Sesión N° | Tema                          | Fecha  | Guía                                                        |
|:---------:|:-----------------------------:|:------:|:-----------------------------------------------------------:|
| 0         | Herramientas de SW para OAC   | 01-Set |                                                             |
| 1         | Lenguaje ensamblador 32 bits  | 08-Set | [Link](Lenguaje-ensamblador)                                |
| 2         | Lenguaje ensamblador 64 bits  | 15-Set | [Link](Lenguaje-ensamblador)                                |
| 3         | Operaciones en punto flotante | 22-Set | [Link](Punto-Flotante-y-Convenciones-de-llamadas-a-función-en-64-bits) |
| 4         | Calling conventions           | 29-Set | [Link](Punto-Flotante-y-Convenciones-de-llamadas-a-función-en-64-bits) |
| 5         | Manejo de memoria             | 06-Oct | [Link](Memoria)                                             |
| 6         | SIMD                          | 10-Nov | [Link](SIMD-(Single-Instruction-Multiple-Data))             |
| 7         | POSIX Threads                 | 17-Nov | [Link](POSIX-Threads)                                       |
| 8         | Multiprocessing               | 24-Nov | [Link](https://nbviewer.org/github/stefano-andre/sobre-python/blob/main/python-multiprocessing.ipynb)    |
| 9         | Métricas de paralelismo       | 24-Nov |                                                             |
| 10        | Manejo de archivos            | 01-Dic | [Link](Operaciones-de-Entrada-Salida-y-archivos)            |

> **NOTA: el enunciado del laboratorio 9 estará disponible al culminar el laboratorio 8 y la fecha de entrega será al inicio del laboratorio 10. No habrá extensión de plazo, ni entregar por correo.**

# Estructura del laboratorio

- 8:00pm - 8:05pm: ingreso a zoom, y se habilita el link de GitHub Classroom en PAIDEIA.
- 8:05pm - 8:10pm: indicaciones generales.
- 8:10pm - 9:30pm: desarrollo de laboratorio, y asesoría de JPs.
- 9:30pm - 9:45pm: _push_ de la solución al repositorio del alumno.
- 9:45pm - 10:00pm: prueba de salida. **NO se aceptarán entregas luego de las 10:00pm**

> **NOTA: prohibido todo medio de comunicación entre alumnos.**

# Jefes de laboratorio

|           JP          |              e-mail           |
|:---------------------:|:-----------------------------:|
| Sebastian Herrera     | s.herrera@pucp.edu.pe         |
| Jeremi Cardenas       | jeremi.cardenas@pucp.edu.pe   |
| Stefano Sosa          | stefano.sosac@pucp.edu.pe     |
| Victor Vergara        | victor.vergarah@pucp.pe       |
| Daniel Gonzalez       | daniel.gonzalez@pucp.pe       |
| Rogelio Alfaro        | rogelio.alfaro@pucp.edu.pe    |
| Juan de Dios Segura   | juand.segura@pucp.edu.pe      |
| Franccesco Jaimes     | fjaimes@pucp.edu.pe           |
| Carlos Leon           | cleons@pucp.pe                |
| Jose Pajuelo          | jpajuelo@pucp.pe              |

# Políticas antiplagio
> Presentar las ideas de otra persona como propias, ya sea textualmente o reformuladas con sus propias palabras, es una **falta académica grave con graves consecuencias**. Familiarícese con la discusión sobre plagio en las políticas de nuestro campus.

* [Cómo encontrar y utilizar información: recursos y tips](https://guiastematicas.biblioteca.pucp.edu.pe/formacion/plagio)
* [¿Por qué y cómo debemos combatir el plagio?](https://www.pucp.edu.pe/documento/por-que-y-como-debemos-combatir-el-plagio/)


