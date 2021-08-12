# Introducción

**POSIX threads**, por lo general llamados **pthreads**, es un modelo de ejecución en paralelo, que permite que un programa pueda controlar múltiples flujos de trabajo (_threads_) en simultáneo. Un _thread_ se compone de un _ID_, un _program counter_, un conjunto de registros, y una pila o _stack_. Los _threads_ comparten el segmento de código (**.text**), el segmento de datos (**.data**), y otros recursos del sistema operativo como archivos abiertos y señales, con otros _threads_ que estén **dentro del mismo proceso**. Por lo general, un proceso solo dispone de un _thread_, pero si despliega múltiples _threads_, podrá realizar más de una tarea en simultáneo.

## Beneficios

* Capacidad de respuesta:
Implementar una aplicación con varios _threads_ permite que el programa continue su ejecución incluso si parte de este está bloqueado, o está ejecutando una operación extensa. De esta forma se incrementa la capacidad de respuesta.
* Compartir recursos:
Por defecto, los _threads_ comparten memoria y otros recursos del proceso al que pertenecen. El beneficio de compartir el segmento de código y datos es que permite a la aplicación tener varios _threads_ trabajando dentro de un mismo espacio de direcciones.
* Economía:
Alojar memoria y recursos para crear un proceso es costoso. Como los _threads_ comparten recursos es menos costoso desplegar _threads_ y commutar entre estos.
* Uso de arquitecturas de varios procesadores:
En estas arquitecturas hay una cantidad de _threads_ por procesador y eso permite aumentar el paralelismo de la aplicación.

# Funciones básicas del API

El API y su uso puede variar según el sistema operativo que se use. Para los ejemplos que se van a presentar se hará uso del API para sistemas operativos basados en Linux, en específico, para Ubuntu 18.04, por medio de la librería `pthread.h`. El modelo de programacion con _pthreads_ utiliza [funciones propias](https://pubs.opengroup.org/onlinepubs/7908799/xsh/pthread.h.html) para poder ralizar la configuración de threads y la comunicación entre ellos. 

