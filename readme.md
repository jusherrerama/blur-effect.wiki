# blur-effect

## Synopsis
En el caso de estudio presentado en este repositorio, se realiza un proceso de alteración a distintas imágenes, el objetivo es aplicar varios niveles del efecto de difuminado o borroso, y comparar la diferencia que existe en el uso del mismo algoritmo de forma paralelizada con distintos números de hilos.	También es importante mencionar que existen múltiples modelos de programación paralela, en este proyecto se implementaron  3  modelos diferentes (Click para ver la descripción del programa): 
- [Posix](https://github.com/jusherrerama/blur-effect/wiki/Posix)
- [OpenMP](https://github.com/jusherrerama/blur-effect/wiki/OpenMP)
- [CUDA](https://github.com/jusherrerama/blur-effect/wiki/CUDA)

En este repositoro encontrara 3 carpetas con el nombre de uno de los modelos de programación implementado, dentro de cada una de estas encontrara  los archivos necesarios para la compilación y la ejecicion del programa, ademas de una carpeta con los resultados de la ejecución de los programas con todos los kernels ( 3,5,7,9,11,13.15 ) y todas las imágenes ( 4k.jpg , 1080.jpg , 720.jpg ). 
 
## Prerequisites and installation
1. Prerequisites
Usted debera tener instalado: 
	- OpenCV.
	- libpng.
	- gnuplot.


2. Installation
	- OpenCV:
		- sudo apt-get install libopencv-dev
		- sudo apt-get install opencv-data	
	- libpng:
		- sudo apt-get install libpng-dev
	- gnuplot
		- sudo apt-get install gnuplot


## Compilation
El archivo _blur-effect.cpp_ es el que contiene la lógica del blur effect basado en el modelo posix.


- [Posix](https://github.com/jusherrerama/blur-effect/wiki/Posix)

	El archivo _blur-effect.cpp_ es el que contiene la logica del blur effect basado en el modelo  Posix.
	
	Comando de compilación del programa blur-effect.cpp: 

 	g++ -pthread blur-effect.cpp -o blur-effect `pkg-config --cflags --libs opencv` 

	 

- [OpenMP](https://github.com/jusherrerama/blur-effect/wiki/OpenMP)

	Comando de compilación del programa blur-effect.cpp:

 	g++ -fopenmp blur-effect.cpp -o blur-effect `pkg-config --cflags --libs opencv`

- [CUDA](https://github.com/jusherrerama/blur-effect/wiki/CUDA)
	
	Comando de compilación del programa gpu.cu :

	make

## Execution Example
En cada una de las carpetas  se encuentran 3 imágenes con diferente resoluciones ( 4k, 1080p , 720p ), estas tres imágenes se podrán utilizar para la ejecución del algoritmo.

Para la ejecución del programa tenga en cuenta que :

_imageEntrada.png:_ Es el nombre de la imagen a la cual se le aplicara el efecto. (4k.png). 
_imageSalid.png:_ Es el nombre la imagen resultado luego de haberle aplicado el efecto. (4kout.png).
_TamañoKernel:_ Es un entero que define el tamaño del kernel para aplicar el efecto.
_NumeroHilos:_ Es un entero que define el numero de hilos  que el programa lanzara cuando este relizando el 
proceso del efecto borroso.

- [Posix](https://github.com/jusherrerama/blur-effect/wiki/Posix)

	Para este caso el numero de hilos podrá variar entre 1 y 16.

	Comando de ejecución de blur-effect:	

	./blur-effect imageEntrada.png TamañoKernel NumeroHilos;
	

	Al terminar la ejecución, la imagen con el efecto borroso aplicado es mostrado en pantalla.

- [OpenMP](https://github.com/jusherrerama/blur-effect/wiki/OpenMP)	

	Para este caso el numero de hilos podra variar entre 1 y 16.
	
	Comando de ejecución de blur-effect:

	./blur-effect imageEntrada.png TamañoKernel NumeroHilos; 


	Al terminar la ejecución, la imagen con el efecto borroso aplicado es mostrado en pantalla.

- [CUDA](https://github.com/jusherrerama/blur-effect/wiki/CUDA)

	Para este caso el numero de hilos podrá variar entre 1 y (es recomendable)   tres veces el numero de cores de la gpu .

	Comando de ejecución de gpu.cu :

	./gpu imageEntrada.png imageSalid.png TamañoKernel NumeroHilos;  

	
	Al terminar la ejecucion, la imagen con el efecto borroso aplicado es Guardado en la misma carpeta raiz con el nombre asignado.



## Tests
Para cada programa se ejecutaron una serie de pruebas variando la cantidad de hilos, el tamaño del kernel y la resolución de la imagen. En cada una de las carpetas se encuentra un script que correra estas pruebas.

Lo que harán estos scripts es guardar en la carpeta results , los resultados de las ejecuciones del programa principal en un archivo de texto, el nombre de este archivo  empezara con el nombre de la imagen seguido del tamaño del kernel que fue utilizado y dentro de este archivo se encuentran dos columnas , una representa a los hilos y la otra al tiempo de ejecución de dicho hilo. Por ejemplo el archivo 4kk3.txt guardar los resultados de la ejecucion del programa con la imagen de resolucion 4k y con un kernel de 3.

Ademas de los scripts, en cada una de las carpetas se encuentra el programa   speedup.c , el cual sera encargado de tomar la informacion (tiempo e hilos) de cada uno de los archivos antes descritos para sacar   los SpeedUp de estos resultados. Este programa guarda un archivo   cuyo nombre empezara con speedup y terminraa con el nombre del archivo del cual toma la informacion. Por ejemplo speedup4kk3.txt toma el speedup del archivo 4kk3.txt. Los scripts tambien ejecutan este programa.

	Comando de compilación del programa speedup.c:

		 gcc speedup.c  -o speedup
	
	Comando de ejecucion de speedup:

		./speedup


- [Posix](https://github.com/jusherrerama/blur-effect/wiki/Posix)

	El script de ejecucion de este programa variara de 1 hasta 16 hilos , para cada combinacion  de tipo de imagen y tamaño de kernel.

- [OpenMP](https://github.com/jusherrerama/blur-effect/wiki/OpenMP)	

	El script de ejecucion de este programa variara de 1 hasta 16 hilos , para cada combinacion  de tipo de imagen y tamaño de kernel.

- [CUDA](https://github.com/jusherrerama/blur-effect/wiki/CUDA)

	El script de ejecucion de este programa variara de 3 hasta 1000 hilos, yendo de 30 en 30 , para cada combinacion  de tipo de imagen y tamaño de kernel.



Comando de ejecución de script :

	./script;  

## Graph the results
Una vez ejecutado los scripts, en las carpetas de los resultados (dentro de las carpetas de cada modelo) , habra 6 archivos que seran los encargados de graficar nuestros resultados para una mejor interpretacion de ellos. Estos archivos son:
- t_4k.p :  Archivo para graficar el numero de hilos vs el tiempo para una imagen de resolucion de 4k con todos los tamaños de kernel (3...15).
- t_1080.p  :  Archivo para graficar el numero de hilos vs el tiempo para una imagen de resolucion de 1080p con todos los tamaños de kernel (3...15).
- t_720.p :  Archivo para graficar el numero de hilos vs el tiempo para una imagen de resolucion de 720p con todos los tamaños de kernel (3...15).
- ts_4k.p :  Archivo para graficar el numero de hilos vs el SpeedUp para una imagen de resolucion de 4k con todos los tamaños de kernel (3...15).
- ts_1080.p :  Archivo para graficar el numero de hilos vs el SpeedUp para una imagen de resolucion de 1080p con todos los tamaños de kernel (3...15).
- ts_720.p :  Archivo para graficar el numero de hilos vs el SpeedUp para una imagen de resolucion de 720p con todos los tamaños de kernel (3...15).


Para ejecutar estos archivos basta ingresar lo siguiente por consola:

	1. Entrar al entorno de gnuplot	
		gnuplot  
	2. Cargar el archivo de la grafica que se desea ver
		load 'nombre_del arcivo'
	
## Contributors


	- Sebastian Moreno
	- Sebastián Herrera
## License

A short snippet describing the license (MIT, Apache, etc.)