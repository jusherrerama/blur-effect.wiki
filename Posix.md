
***
# Parallel computing :  Blur effect whit Posix

> POSIX significa Portable Operating System Interface (for Unix).  Es un estándar orientado a facilitar la creación de aplicaciones aplicaciones confiables y portables. La mayoría de las versiones populares de UNIX ( Linux, Mac OS X) están cumpliendo este estándar en gran medida. La biblioteca para el manejo de hilos en POSIX es pthread.

> Un proceso convencional se caracteriza por:
> * Ser la unidad de propiedad de recursos, es decir, un conjunto de recursos asignados a un proceso, en particular:  
> 	- Espacio de direcciones virtuales que contiene la imagen del proceso
> 	- Otros recursos que puede solicitar (dispositivos de E/S, archivos, etc.)
> * Ser la unidad de ejecución:  
> 	- Es una determinada secuencia de instrucciones, ejecutadas dentro de la imagen de memoria de un proceso (en su contexto)
> 	- Esta secuencia se puede intercalar con las secuencias de otros procesos (mediante cambios de contexto) y alcanzándose de este modo concurrencia a nivel de procesos

> La noción de hilo de ejecución (thread) surge cuando el sistema operativo gestiona independientemente las dos características fundamentales de un proceso tradicional, luego los hilos son unidades de procesamiento que comparten segmentos de memoria de datos, archivos abiertos y otros recursos.

***
![posix](https://github.com/jusherrerama/blur-effect/blob/master/wiki/posix.png)
***
## Programa blur-effect.c

> Este programa fue codificado en el lenguaje C, con la ayuda de la librería _png.h_ mediante el uso de memoria dinámica y apuntadores. El procedimiento llevado a cabo es la extracción de información de los píxeles de la imagen. La imagen  es representada en una matriz de tamaño n x m,en donde cada posición tiene un arreglo de tamaño 3  en donde se almacenan los valores determinados de RGB .