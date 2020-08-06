### Se va a ver el último tema del curso.
## _Minimal Spanning Tree_ (Árbol de Expansión Mínima)
Un grafo no dirigido se usa para modelar relaciones simétricas entre vértices de este. cualquier arco (v,w) de un grafo no dirigido, es igual al arco (w,v).

Un árbol es un subconjunto del grafo que está conectado y no tiene ciclos.
* si tiene n vértices, tiene n-1 arcos.
* Existe un único camino entre dos vértices del árbol.
* Si un arco se añade, sin importar en qué lugar, resulta en un ciclo.
* Si todos los vértices están en el árbol, entonces es un grafo conectado.
Eventualmente, un grafo podría tener varios árboles de expansión mínima, en un caso de que se puedan usar los pesos de las aristas, se debe seleccionar el árbol que tenga el menor costo (la suma más baja del costo de sus aristas).


Para calcular esto existen dos algoritmos.
### Algoritmo de Prim
* Crece el árbol en etapas sucesivas. En cada etapa, un nodo se selecciona como la raíz, se añade un arco 
* Se va seleccionando nodo a nodo y se marca como conocido cuando ya la ruta hacia un nodo se definió. Para esta ruta, no se suman los costos o pesos de la ruta total, como se haría en Dijkstra.

### Algoritmo de Kruskal
* Selecciona las aristas en orden ascendente, y acepta un arista si no causa un ciclo.
* Mantiene un _bosque_ (colección de árboles). Inicialmente todos son nodos únicos.
* y y v están en el mismo conjunto, si están conectados.
* Se completa el algoritmo cuando al conectar todos los nodos, el bosque se convierte en uno que tiene solo un árbol.
