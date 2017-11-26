
***
# Parallel computing :  [Blur effect](https://github.com/jusherrerama/blur-effect/wiki/BLur-effect)

***
![par](https://github.com/jusherrerama/blur-effect/blob/master/wiki/parallel.jpg)
***
> El paralelismo computacional es un paradigma de programación que consiste en ejecutar múltiples instrucciones de forma simultánea mediante el uso de procesadores multicore. El principio básico de la paralelización es dividir grandes procesos en varios de menor cantidad de instrucciones y que se ejecuten de forma sincrónizada, con la expectativa de que su tiempo de ejecución se disminuya respecto al proceso secuencial. Existen distintas formas de paralelismo, entre las más destacadas se encuentran a nivel de instrucción, de datos y de tareas.  

> El gran auge de este modelo de programación está basado en las notables ventajas que posee su implementación en distintos sectores de la industria, ciencia e investigación en relación con el rendimiento y costo de operación. Adicionalmente se ha presentado como una solución a las limitaciones físicas que impiden el aumento de las frecuencias de los procesadores actuales.  

***
![hilos](https://github.com/jusherrerama/blur-effect/blob/master/wiki/hilos.png)
***
> Un software codificado con base en el paradigma paralelo posee mayor complejidad que uno secuencial, ya que se necesita considerar eventos adicionales, distintos, que podrían afectar la correctitud de los algoritmos. Cabe resaltar que no todos los programas se pueden paralelizar, dado que, existen procesos que requieren del resultado o información de un proceso anterior para completar su procedimiento y obtener un correcto funcionamiento.  

> En el caso de estudio presentado en este repositorio, se realiza un proceso de alteración a distintas imágenes. El objetivo es aplicar varios niveles del efecto de difuminado o borroso, y comparar la diferencia que existe en el uso del mismo algoritmo de forma paralelizada con distintos números de hilos.

>  Existen multiples modelos de programación paralela . Un modelo de programación paralela es un modelo para escribir programas paralelos los cuáles pueden ser compilados y ejecutados. El valor de un modelo de programación puede ser juzgado por su generalidad (Si las soluciones ofrecidas son óptimas a comparación de diferentes arquitecturas o soluciones existentes), y su rendimiento (Eficiencia, precisión o velocidad de la ejecución). 
***
![models](https://github.com/jusherrerama/blur-effect/blob/master/wiki/models.png)
 ***
>  Este efecto fue implementado con modelos diferentes (POSIX, OpenMP y CUDA) , es decir se realizo 3 programas diferentes:
- blur-effect.c  - Para [Posix](https://github.com/jusherrerama/blur-effect/wiki/Posix)
- blur-effect-omp.c - Para [OpenMP](https://github.com/jusherrerama/blur-effect/wiki/OpenMP)
- gpu.cu - Para  [CUDA](https://github.com/jusherrerama/blur-effect/wiki/CUDA)


