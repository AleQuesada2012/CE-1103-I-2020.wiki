realizamos el quiz 7.

en las parejas del quiz 6 investigamos de árboles n-arios y B.
## Árboles n-arios
* Se define un número **n**, es el máximo número de hijos que puede tener un hijo.

No es tan fácil accesar al hijo de un nodo, pues no se sabe cuántos hijos tiene. La estrategia es que el nodo padre le de acceso al nodo que está más a la izquierda y establece una relación entre los hermanos para recorrerlos como lista. Se llama _first child-next sibling_.

## Árboles B
Los árboles anteriores se podían almacenar en la memoria principal (RAM). Cuando la estructura es muy grande, requiere guardarse en disco, para eso se usan estos árboles.
* Tienen un orden _m_.

En un árbol de orden m, o sea, m-ario:
* Todas las hojas están en el mismo nivel (está perfectamente balanceado).
* Los nodos se llaman **páginas**.
* Todas las páginas internas, excepto la raíz, tienen un máximo de _m_ ramas (no vacías), y un mínimo de m/2.
* Las llaves en cada página interna son _cantidad de ramas - 1_. Las llaves dividen a las ramas de la misma forma que un árbol de búsqueda.
* La raíz tiene un máximo de _m_ ramas.
* El propósito del árbol es reducir la profundidad, igual que el _AVL_, pero este sí está perfectamente balanceado. Se reducen así la cantidad de accesos al disco, y su duración.

La idea es que las hojas estén llenas a la mayor cantidad posible, para que no se convierta en un simple árbol binario. Significa que todas las páginas tienen al menos m/2 ramas, hasta _m_. No se permite que tengan menos de m/2.

* El orden _m_ se escoge según el disco.
* Este árbol crece hacia arriba (como un árbol real).

### Insertion con `insert()`.
1. Se busca la _key_ por insertar en el árbol. Va a haber una ruta de búsqueda determinada por las llaves en las páginas.
2. Si la llave no está, la ruta de búsqueda termina en una hoja.
3. Si la hoja no está llena, se inserta.
4. Si la hoja está llena, se hace un split de esta.
 