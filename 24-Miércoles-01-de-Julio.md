continuamos los árboles B.
#### `delete()`
Es análogo a la inserción, pero más complejo, tiene varios casos.
1. Hay una llave _k_ que está en un nodo _x_, el cual es una hoja y tiene más de m/2 keys.
2. la llave _k_ pertenece a un nodo _x_ que no es una hoja.
    * 2a: el nodo predecesor tiene más llaves de las permitidas, se elimina _k_ y se sustituye conla llave predecesora del nodo que tenía más.
    * 2b: muy parecido al anterior, pero se escoge la llave sucesora.
    * 2c: ambos nodos, pred. y suces. tienen el mínimo de permitidos.
3. 
    * 3a: se quiere eliminar un nodo, y su predecesor, sucesor y raíz tienen la misma cantidad de nodos.
    * 3b: el nodo sucesor tiene más del mínimo.

## Árbol B+
los datos se almacenan solo en nodos hoja. Las páginas internas solo se usan para guardar las llaves de la estructura.

## Árbol B*
* Cada nodo, menos la raíz, tiene a lo sumo _m_ hijos.
* Cada nodo excepto la raíz y las hojas, tiene al menos _(2m - 1)/3_ hijos.
* La raíz tiene al menos 2, y a lo sumo _2( (2m - 2)/3 ) + 1)_ hijos.

Las inserciones se hacen sin hacer tanto split de nodos, prefiere hacer rotaciones internas.

-------------
realizamos la actividad 3 en grupos