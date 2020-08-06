# Estructuras de Datos Generales
## Grafos
agrupa entidades físicas o conceptuales, contiene
* Vértices, nodos o puntos.
* Aristas, arcos o líneas.

Un grafo se denota como _G = {V,A}_ donde V y A son conjuntos.
puede ser dirigido o no dirigido.
### Dirigido
líneas con dirección entre los puntos.
### No dirigido
líneas que solo determinan conexión.

* Una arista puede tener un _peso_ asociado a ella, que representa el costo de recorrerla.
* El grado de un vértice es la cantidad de aristas conectadas a este, en un grafo no dirigido. En uno dirigido, hay un grado de input o incoming, y grado de output o outgoing.
* Una ruta _P_ es un conjunto de vértices que conforman el camino a otro. _P = {v0, v1, v2, ..., vN}_. Si los vértices entre v0 y vN son diferentes, es una ***ruta simple***.
* Un ciclo es una ruta simple que inicia y termina en el mismo sitio.
* Un _DAG_, grafo dirigido acíclico es un grafo con direcciones donde no hay ciclos.
* Un grafo es **conectado** si existe una ruta entre cualquier par de nodos que lo compongan.
* Un grafo es **fuertemente conectado**, si es conectado y dirigido.

Se pueden representar grafos de dos formas:
1. Un arreglo bidimensional (matriz de adyacencia).
2. Representación dinámica (lista de adyacencia).
La elección depende del grafo. Si es muy denso (tiene muchos arcos) es mejor una matriz que una lista.

## Matriz de Adyacencia
* Si el grafo es no dirigido, le pongo un 1 al espacio de la matriz que relaciona dos nodos si se comunican, y un 0 si no.
* Si el grafo es dirigido, en vez de un 1 se pone el peso de la arista de comunicación.
Recorrer un grafo implica visitar todos los nodos alcanzables desde uno específico.
Se puede recorrer con _FIFO_ o _LIFO_.