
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

> Este programa fue codificado en el lenguaje C, con la ayuda de la librería _libpng (png.h)_ mediante el uso de memoria dinámica y apuntadores.  
## Compilacion
`gcc blur-effect.c -lpng -pthread -o blur-effect`
- `-lpng` para incluir librería libpng.
- `-pthread` para incluir  librería POSIX.
- `-o blur-effect` para asignarle el nombre de "blur-effect" a el ejecutable. 
## Ejecucion
`./blur-effect 1080.png 1080k3.png 3 5` 
	Donde:
			- 1080.png: es la imagen png a tomar para aplicarle el efecto borroso.
			- 1080k3.png:  es el nombre de la imagen resultado.
			- 3 :  Es  tamaño del kernel a tomar (3,5,7,9,11,13,15)
			- 5 :  Es el numero de hilos ( 1...16 )
## Procedimiento

1. Extracción de información de los píxeles de la imagen( pasada en los parámetros de ejecución) .La librería  _libpng_  ofrece varias herramientas para  poder leer la imagen y manejar los pixeles de la imagen a nuestro gusto aca  [libpng](http://www.libpng.org/pub/png/book/chapter13.html) podrá ver algunos ejemplos de la implementacion de esta librería.
La función `void read_png_file(char* file_name)`  recibe el nombre de la imagen a procesar. Aca lo que se hace es sacar la informacion util de la imagen tal como el numero de pixeles que tiene la imagen a lo ancho  ( `width = png_get_image_width(png, info);` ) ,el numero de pixeles que tiene la imagen a lo largo ( `height = png_get_image_height(png, info); `, entre otros. Luego se reserva el espacio de memoria para cada bit y se guarda la dirección de memoria del primer bit en un apuntador de tipo png_bytep : `png_bytep * rowPointer;` de la siguiente manera : `png_read_image(png, rowPointer);`



La imagen  es representada en una matriz de tamaño n x m,en donde cada posición tiene un arreglo de tamaño 3  en donde se almacenan los valores determinados de RGB.

