LINUX (GNU/LINUX) es un sistema operativo tipo UNIX que cuenta con numerosas distribuciones. Este sistema es de código abierto y cuenta con una comunidad amplia para sistemas de cómputo y sistemas embebidos en general. Tal como sucede con otros sistemas operativos, las distribuciones de LINUX pueden ser utilizadas  a través de una interfaz gráfica o por línea de comandos, siendo la segunda de interés para el curso. En esta sección se darán los comandos básicos que permiten una interacción con el terminal a través de Ubuntu, así como los requerimientos mínimos para la compilación y ejecución de programas en C y Python.

# Comandos básicos en el terminal
\item \textbf{pwd}: (print working directory) Imprime el directorio de trabajo. En terminos sencillos te muestra la ruta o directorio en la cual te encuentras cuando estás en una terminal linux.

\item \textbf{cd}: (change directory) Si se coloca solo, dirige  al directorio raíz. Adicionalmente, se puede combinar con otras rutas para dirigirse a otros directorios:
\vspace{3mm}
\begin{itemize}
    \setlength\itemsep{1em}
    \item \textbf{cd $\sim$} : ir al directorio home
    \item \textbf{cd $\sim$/papers}: ir a /home/user/papers
    \item \textbf{cd $\sim$arqui}: ir a /home/arqui
    \item \textbf{cd dir}: ir al directorio dir (relativo)
    \item \textbf{cd /dir1/dir2/dir3:} ir al directorio dir3 (absoluto)
    \item \textbf{cd - }: regresar al último directorio
    \item \textbf{cd ..}: subir una jerarquía de directorio
\end{itemize}
  
\item \textbf{mkdir} nombre-directorio:(make directory) Crea un directorio con el argumento de entrada el que se quiere crear. Ejemplo: \textit{mkdir prueba} crearía el directorio prueba.

\item \textbf{rmdir} nombre-directorio: (remove directory) Borra el directorio.Considerar que antes de borrar un directorio, éste se debe encontrar  vacío, de lo contrario se mostrará un mensaje de error. Ejemplo  \textit{rmdir prueba} borrará el directorio prueba.

\item \textbf{tree}:  Muestra una estructura de árbol de directorios a partir del directorio actual
de trabajo.

\end{enumerate}

\newpage
\section{MANEJO DE ARCHIVOS EN LINUX}

Linux maneja básicamente archivos ordinarios, directorios y archivos especiales.
Linux maneja tres tipos de archivos/directorios: \vspace{3mm}
\begin{enumerate}[label=\arabic*)]
  \setlength\itemsep{1em}
\item \textbf{Archivo ordinario}: También llamado regular. Consiste en textos, imágenes, instrucciones de programas (código fuente), entre otros.

\item \textbf{Directorios}: Se manejan internamente como si fueran archivos (archivos de directorio), cuyo contenido es conocido por el \textit{file system driver\footnote{Software que se encarga de administrar y organizar el contenido de archivos en el sistema operativo}}.

\item \textbf {Archivos especiales}: Tienen un significado especial y generalmente están asociados a
los dispositivos entrada y salida (I/O devices) o de comunicación entre procesos (\textit{pipes}).
\end{enumerate}
\vspace{5mm}
Así mismo, existen comandos de utilidad que permiten interactuar con estos archivos o directorios:
\vspace{5mm}

\begin{enumerate}
  \setlength\itemsep{1em}

\item \textbf{find}: Busca a partir del
directorio que se le indique, y en forma descendente, cualquier archivo (por nombre,
tamaño, permisos, etc.). Se pueden emplear comodines como el * (cualquier grupo de
caracteres de longitud mayor o igual a 0)y el ? (un solo carácter).

Ejemplo:  \textit{find / -name \*ing.h -print} \newline
Este comando debería buscar desde el directorio
raíz y en forma descendente todos los archivos que contengan los caracteres “ing.h” al final del nombre, y una vez hallados imprime su ubicación.

\item \textbf{cp}: Copia archivos
\begin{lstlisting}[language=bash]
  $ cp <nombre_archivo_original> <nombre_archivo_copia>
\end{lstlisting}
\newline Copia un archivo en uno nuevo con otro nombre. 
\newline 
\begin{lstlisting}[language=bash]
  $ cp <archivo1> <archivo2> ....directorio
\end{lstlisting}

\newline Copia los archivos enumerados al directorio indicado (el cual ya debe existir) con los mismos nombres.

\item \textbf{rm}: (remove) Elimina archivos. \newline  rm \textless nombre\_archivo\textgreater


\item \textbf{ls}: (list) Muestra el contenido del directorio de trabajo o de cualquier otro directorio que se le indique. Si se le invoca sin argumentos, muestra los nombres de los
archivos sin ninguna otra información:

ls

Pero si se desea una descripción más detallada puede usarse la opción –l:

ls -l

Esta opción muestra un listado de archivos en formato largo, en el directorio actual
(a menos que se indique alguno como argumento).