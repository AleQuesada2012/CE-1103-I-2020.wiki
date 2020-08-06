nos pasaron una lista para verificar que tengamos los recursos necesarios en caso de virtualizar el curso.
## Arreglos (_Arrays_)
tienen limitaciones:
* cambiar su tamaño es demandante, porque habría que crear uno nuevo y transferirle los datos del arreglo anterior.
* los datos están juntos secuencialmente en la memoria, por lo que insertar elementos implica modificar la posición de los existentes.
## Matrices
una matriz puede verse como un arreglo bidimensional, o un arreglo de arreglos. Se puede declarar como:
* ```int [][] nums = new int [5][4]``` que cada número indica la cantidad de filas y columnas que tendrá.
## Listas Enlazadas (_Linked Lists_)
Son estructuras de datos **lineales**, cada elemento es un objeto separado y no necesariamente están juntos secuencialmente en memoria. Estos elementos se llaman Nodos.
También se les llama estructuras dinámicas, porque el número de nodos no es fijo, puede alargarse o hacerse más pequeña según se requiera. Cualquier programa que necesite manejar cantidades indefinidas de objetos, utiliza una lista de este tipo.
### Nodo
* Contiene un espacio para el dato, y una referencia a otro u otros nodos. Así se logra que no estén juntos pero sí se relacionen.
* El último nodo en una lista tiene referencia nula, es decir, apunta a `null` pero sí puede tener un elemento en su dato.

----------------------------------------------
repaso Viernes 08 de mayo

iniciamos con una actividad en _Kahoot_, repasamos los patrones de diseño, según su propósito y vimos ejemplos. También repasamos los patrones específicamente el _MVC_.