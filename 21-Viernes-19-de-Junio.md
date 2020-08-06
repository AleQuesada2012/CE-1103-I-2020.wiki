Realizamos una actividad en parejas
## Árboles AVL
* Es perfectamente balanceado si todos los nodos hoja están en el mismo nivel
* Cada nodo tiene un factor de balanceo, se define como la altura de su subárbol derecho menos la altura del izquierdo. Para estar balanceado, este factor debe estar en [-1, 0, 1].
 #### Operación `insert()`
Hay que validar si el árbol sigue balanceado después de cada inserción, si no es así, se debe restaurar su balanceo con rotaciones. Solo los nodos en la ruta desde la inserción a la raíz se pudieron haber desbalanceado. 

--------------
hicimos el quiz 6