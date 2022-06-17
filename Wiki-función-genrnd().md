# Módulo random

En la función **genrnd()** se debía generar una lista de 50 números aleatorios, para la cual utilizamos la función **randrange()** del módulo **"random"**

La función **randrange()** devuelve enteros que van desde un valor inicial a otro final separados entre sí un número de valores determinados. Esta separación (o paso) se utiliza en primer lugar con el valor inicial para calcular el siguiente valor y los sucesivos hasta llegar al valor final o al más cercano posible.

Para nuestra función `genrnd()` usamos un rango de 1 a 100 de valores para asignarle a la lista. 

`for i in range(50):
           lista_aleatoria.append((randrange(1, 101)))`

[Bibliografia](https://python-para-impacientes.blogspot.com/2015/09/el-modulo-random.html)
