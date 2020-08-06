hicimos una actividad fuera de lo lectivo, para hablar de la virtualidad del semestre.

Repasamos los árboles binarios.
## Operación `contains(element)`
* Retorna `true`si un nodo contiene el `element`, o `false` si no existe.
* Si el árbol está vacío, retorna `false`, sino, busca los elementos con llamadas recursivas.
* Utiliza el método `compareTo()`, que retorna 1 si la comparación es de mayor-menor, -1 si es menor-mayor, o 0 si son iguales.

## Operación `min()/max()`
* Busca el menor o mayor elemento en algún nodo del árbol
## Operación `insert()`
* Para insertar, recorre el árbol igual que un `contains()`, si se encuentra el elemento, no hace nada (pues no pueden repetirse) o actualiza el nodo. Si no, inserta el elemento en la última posición de la ruta recorrida (cuando llega a un nodo hoja, su referencia al `right` o `left` debe ser `null`).
## Operación `delete()`
* Es la operación más difícil
* Se deben evaluar tres opciones:
    1. El nodo es una hoja
    2. El nodo tiene un hijo
    3. El nodo tiene dos hijos

Cuando el nodo tiene dos hijos, la estrategia es reemplazar el nodo con el de mayor valor de su subárbol derecho, o el de mayor valor del subárbol izquierdo, y luego eliminar el nodo recursivamente.