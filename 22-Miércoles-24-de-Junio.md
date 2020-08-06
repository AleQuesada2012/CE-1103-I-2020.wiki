repasamos la condición de insert en un AVL, y cómo se puede violar la condición de balanceo.
## Árboles _Splay_
Son árboles binarios que intentan mantener los nodos más utilizados, cerca de la raíz. El árbol no requiere cuidado del balanceo.

Hay diferentes rotaciones:
* Zig
* Zag
* Zig-Zag
* Zig-Zig
* Zag-Zag

vimos las diferentes operaciones que pueden tener, como `insert()`, `find()`, `findMin()`, `findMax()`, `deleteMin()`, `deleteMax()`, `remove()`.

Es más sencillo eliminar la raíz en este árbol que en los vistos anteriormente.

## Árbol Heap
Tienen rápida inserción, comparado con arrays o listas. Es un árbol binario, pero se implementa por medio de arrays, y cumple la **Condición de Heap**.

* **Completo**: si hay una posición libre para insertar, no puede tener nodos a la derecha o debajo.
* **Condición de Heap**: cada llave de cada nodo debe ser mayor a las lalves de sus nodos hijos, por que se quiere implementar una cola y mantener prioridad.
* El padre de un nodo es _(k-1)/2_
* El hijo izquierdo de un nodo es _(2k) - 1_ donde _k_ es su posición
* El hijo derecho de un nodo es _(2k) + 1_ donde _k_ es su posición