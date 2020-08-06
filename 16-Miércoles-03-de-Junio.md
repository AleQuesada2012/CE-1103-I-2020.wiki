hicimos un repaso de Selection y Bubble.
## Insertion Sort
* Su rendimiento es mejor si una parte está ordenada
* Toma el primer elemento de la parte no ordenada, recorre la ordenada hasta encontrar el lugar donde debe insertarse
## Shell Sort
* Está basado en Insertion, es bueno para arreglos de tamaño medio (miles).
* Divide la lista en sublistas, las ordena usando Selection Sort.
* Utiliza un _gap_ que dicta de cuántos elementos es el salto en el que compara un par de elementos. Si el gap es 4, compara de 4 en 4.
* No hay un estándar para escoger el _gap_.
* Después de comparar, y hacer swap de gap en gap, hace otra iteración con la mitad del gap, y así hasta llegar a un gap de 1.
* Consideramos el gap inicial como la mitad de la cantidad de elementos.
## Merge Sort
* Divide la lista en dos, aplica Merge a ambas, al ordenarlas, se comparan entre sí para ordenar la lista completa. Las sublistas se dividen igualmente, hasta tener `n` sublistas de 1 elemento.