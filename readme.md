# blur-effect

## Synopsis
En el caso de estudio presentado en este repositorio, se realiza un proceso de alteración a distintas imágenes, el objetivo es aplicar varios niveles del efecto de difuminado o borroso, y comparar la diferencia que existe en el uso del mismo algoritmo de forma paralelizada con distintos números de hilos.	Tambien es importante mencionar que existen multiples modelos de programación paralela, en este proyecto se implementaron  3  modelos diferentes (Click para ver la descripcion del programa): 
- [Posix](https://github.com/jusherrerama/blur-effect/wiki/Posix)
- [OpenMP](https://github.com/jusherrerama/blur-effect/wiki/OpenMP)
- [CUDA](https://github.com/jusherrerama/blur-effect/wiki/CUDA)

En este repositoro encontrara 3 carpetas con el nombre de uno de los modelos de programacion implementado, dentro de cada una de estas encontrara  los archivos necesarios para la compilacion y la ejecicion del programa, ademas de una carpeta con los resultados de la ejecucion de los programas con todos los kernels ( 3,5,7,9,11,13.15 ) y todas las imagenes ( 4k.jpg , 1080.jpg , 720.jpg ). 
 
## Prerequisites and installation
1. Prerequisites
Usted deberra tener intalada las siguientes librerias:
	- OpenCV.
	- libpng.


2. Installation
	- OpenCV:
		- sudo apt-get install libopencv-dev
		- sudo apt-get install opencv-data	
	- libpng:
		- sudo apt-get install libpng-dev


## Compilation
El archivo _blur-effect.cpp_ es el que contiene la logica del blur effect basado en el modelo posix.


- [Posix](https://github.com/jusherrerama/blur-effect/wiki/Posix)

	El archivo _blur-effect.cpp_ es el que contiene la logica del blur effect basado en el modelo  Posix.
	
	Comando de compilacion del programa blur-effect.cpp: 

 g++ -pthread blur-effect.cpp -o blur-effect `pkg-config --cflags --libs opencv` 

	 

- [OpenMP](https://github.com/jusherrerama/blur-effect/wiki/OpenMP)

	Comando de compilacion del programa blur-effect.cpp:

 g++ -fopenmp blur-effect.cpp -o blur-effect `pkg-config --cflags --libs opencv`

- [CUDA](https://github.com/jusherrerama/blur-effect/wiki/CUDA)
	
	Comando de compilacion del programa gpu.cu :

 make

## Execution Example
En cada una de las carpetas  se encuentran 3 imagenes con diferente resoluciones ( 4k, 1080p , 720p ), estas tres imagenes se podran utilizar para la ejecucion del algoritmo.

Para la ejecucion del programa tenga en cuenta que :

_imageEntrada.png:_ Es el nombre de la imagen a la cual se le aplicara el efecto. (4k.png)
 
_imageSalid.png:_ Es el nombre la imagen resultado luego de haberle aplicado el efecto. (4kout.png)

_TamañoKernel:_ Es un entero que definde el tamaño del kernel para aplicar el efecto.

_NumeroHilos:_ Es un entero que define el numero de hilos  que el programa lanzara cuando este relizando el 
proceso del efecto borroso.

- [Posix](https://github.com/jusherrerama/blur-effect/wiki/Posix)
	Para este caso el numero de hilos podra variar entre 1 y 16.

	Comando de ejecucion de blur-effect:	

	./blur-effect imageEntrada.png TamañoKernel NumeroHilos;
	

	Al terminar la ejecucion, la imagen con el efecto borroso aplicado es mostrado en pantalla.

- [OpenMP](https://github.com/jusherrerama/blur-effect/wiki/OpenMP)	
	Para este caso el numero de hilos podra variar entre 1 y 16.
	
	Comando de ejecucion de blur-effect:

	./blur-effect imageEntrada.png TamañoKernel NumeroHilos; 


	Al terminar la ejecucion, la imagen con el efecto borroso aplicado es mostrado en pantalla.

- [CUDA](https://github.com/jusherrerama/blur-effect/wiki/CUDA)
	Para este caso el numero de hilos podra variar entre 1 y (es recomendable)   tres veces el numero de cores de la gpu .

	Comando de ejecucion de gpu.cu :

	./gpu imageEntrada.png imageSalid.png TamañoKernel NumeroHilos;  

	
	Al terminar la ejecucion, la imagen con el efecto borroso aplicado es Guardado en la misma carpeta raiz con el nombre asignado.



## Tests
Para cada programa se ejecutaron una serie de pruebas variando la cantidad de hilos, el tamaño del kernel y la resolucion de la imagen.
 
	Comando de compilacion del programa speedup.c:

		 gcc speedup.c  -o speedup
	
	Comando de ejecucion de speedup:

	./speedup


- [Posix](https://github.com/jusherrerama/blur-effect/wiki/Posix)
	

- [OpenMP](https://github.com/jusherrerama/blur-effect/wiki/OpenMP)	
	

- [CUDA](https://github.com/jusherrerama/blur-effect/wiki/CUDA)



## Contributors

Let people know how they can dive into the project, include important links to things like issue trackers, irc, twitter accounts if applicable.

## License

A short snippet describing the license (MIT, Apache, etc.)