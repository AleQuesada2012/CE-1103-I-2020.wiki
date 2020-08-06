# Estructuras de Datos Jerárquicas
## Árboles
Combina las ventajas de los arreglos ordenados, y las listas enlazadas. Permite búsquedas, inserciones y eliminaciones rápidas.
Están conformados por _nodos_, unidos por aristas. Los nodos se representan como círculos con un elemento dentro, y las aristas como líneas.
Los nodos están conformados por un dato y una referencia. Los árboles tienen teoría matemática detrás, y son la especialización de los grafos. Son pequeños en su parte alta y grandes en la baja, hay distintos tipos:
* Binarios
* Heap
* AVL
* Splay
* B, B+, B*
* de Expresión
* n-arios


Se dividen en niveles, los nodos que están arriba se llaman "padres". Los nodos en el mismo nivel, no tienen por qué relacionarse. Las líneas punteadas demarcan una ruta, y solo existe una ruta para llegar a un nodo. Pueden haber subárboles.
Tienen distintas aplicaciones: implementar archivos en el sistema, organizar datos. En bases de datos, se almacena en árboles B, también se usan en algoritmos de comprensión.
Recorrer un árbol de nodo en nodo forma una rama. 


Características:
* Raíz: nodo más alto del árbol. Solo existe uno por árbol.
* Todos los nodos que no son la raíz, tienen un arista que van a un nivel más alto.
* Un nodo sin hijos se llama _hoja_
* Nodos con el mismo padre son hermanos
* El largo de una ruta es la cantidad de aristas que tiene. Un nodo tiene una ruta de 0 hacia sí mismo.
* La profundidad de un nodo es el largo de su ruta única desde la raíz
* La altura de un nodo es el largo de la ruta más larga desde el nodo a una hoja.
* Un nodo es _visitado_ si un programa recorre el árbol y llega al nodo para hacer alguna operación, incluido el ver su elemento.
* Traversales de recorrido: visitan el árbol en un recorrido específico.

## Árbol Binario
* Un nodo tiene máximo dos hijos
* Los dos hijos se llaman izquierdo y derecho
* Si el elemento del hijo izquierdo es menor al padre, y el derecho mayor al padre, se llama árbol binario de **búsqueda**
* Se puede desbalancear el árbol dependiendo del orden de inserción.
* Se pueden implementar con arreglos o estructuras enlazadas.