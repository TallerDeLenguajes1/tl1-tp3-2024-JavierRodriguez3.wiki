Las wikis son parte de los repositorios Git. Sirven para alojar documentación sobre el código. Cosas como por ejemplo como se creó, como se usa, funciones, etc.



La memoria estática es una memoria creada previamente a tener los datos alojar, da problemas porque podemos tener datos muy pequeños en una memoria muy larga o viceversa.
La memoria dinámica es exactamente lo contrario, una memoria que se crea luego de tener la cantidad de datos a alojar, por lo que es exactamente como se necesita, y en caso de necesitar mas o que disminuya se puede modificar sobre la marcha.

Unas de las principales diferencias es que la memoria dinámica esta alojada en el HEAP mientras que la memoria estática esta alojada en el STACK. Una desventaja de la memoria dinámica es la dificultad de su uso en comparación a la estática.

Usaríamos la estática cuando sean programas cortos en donde sabemos que cantidad de datos vamos a alojar. Y la dinámica cuando manejamos una gran cantidad de datos y no sabemos el tamaño de los mismos.