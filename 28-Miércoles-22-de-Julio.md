Hicimos el quiz 9.

## Algoritmo de Floyd
Utilizado para obtener la ruta más corta entre todos los nodos (de cualquier nodo, a cualquier otro nodo). Se puede ver como una aplicación repetida de _Dijkstra_, pero utiliza programación dinámica para evitar este proceso.

El algoritmo representa al grafo como una matriz _Do_, con los pesos. Si un arco no existe, el valor es infinito, en la diagonal todo son ceros.

Se genera una matriz _Qo_, su diagonal es de 0's. Si hay infinitos en _Do_, se colocan en _Qo_ ceros en la misma posición. En casos `(i,j)` que sí hay comunicación, se pone el número de la fila en ese momento.

Se van generando matrices D1, D2, y sus auxiliares Q1, Q2, hasta Dn y Qn. 

Para calcular los valores de cada posición en la matriz _k_ de las _n_ iteraciones se usa:
`Dk[i,j] = min( Dk-1[i,j], Dk-1[i,k] + Dk-1[k,j] )`

Para rellenar la matriz _Qk_ para cada _k_, se tiene que `Qk[i,j]` es
* `Qk-1[i,j]  si  Dk-1[i,j] <= Dk[i,k] + Dk-1[k,j]`
* `Qk-1[k,j]  si  Dk-1[i,j] > Dk[i,k] + Dk-1[k,j]`