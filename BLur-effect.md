
***
#  Blur effect

> Hay múltiples métodos para volver borrosa una imagen. En este caso se utilizó un método gausiano de sacar el promedio de los vecinos de un pixel y reemplazarlo por el resultado. El método de desenfoque gaussiano  actúa sobre cada píxel  , estableciendo su valor como el promedio de todos los valores de los píxeles incluidos en un radio definido (kernel). Un valor alto producirá una mayor efecto de desenfoque. Se genera un efecto similar al de una fotografía tomada con una cámara fotográfica desenfocada.
***
![Kernel](https://github.com/jusherrerama/blur-effect/blob/master/wiki/blur.png)
***

###   Estructura del algoritmo 

>  Dada una imagen de _n x m_ píxeles, para cada píxel se hallará el promedio entre sus vecinos cercanos definido por un kernel _k_ , dada la condición `3 <= k <= 15.`
***
![Kernel](https://github.com/jusherrerama/blur-effect/blob/master/wiki/kernel.png)
 

> En la figura se encuentra  el ejemplo de una imagen de tamaño 13 X 7 ( pixeles ) a la cual se le aplicara el blur effect con `kernel = 3 `, donde el cuadro de color azul hace referencia al píxel sobre el cual se encuentra posicionado, y los cuadros amarillos el área  de 3. En este caso se hallará el promedio de todas las celdas de color para cada valor RGB y se le asignará el resultado al píxel posición (cuadro azul). Este procedimiento se realiza para todos y cada uno de los píxeles de la imagen.





