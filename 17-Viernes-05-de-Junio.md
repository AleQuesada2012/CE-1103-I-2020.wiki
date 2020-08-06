Realizamos el quiz 5
## Quick Sort
Uno de los algoritmos más populares. Se calcula un _pivot_, se colocan dos apuntadores en el índice mayor y el menor de la lista. Compara ambos apuntadores, para ver si el mayor tiene un elemento más grande que el pivot, y el menor uno más pequeño. Si no es así, los intercambia, aumenta el índice del apuntador menor, y reduce el del apuntador mayor; se mueven a través de la lista comparándolos con el pivot.
## Radix Sort
* Tiene un enfoque diferente a los demás algoritmos.
* _Radix_ significa la base de un sistema decimal.
* Crea arreglos secundarios con base en el original.


El primer arreglo se usa para contar cuántos elementos del original tienen un dígito `x` en las unidades, el cual va de 0 a 9. Después se suman los valores en el array, acumulando los anteriores. Luego, toma un valor del array, se fija en su dígito de unidades, va a la posición que corresponde a ese dígito, y le resta uno a el elemento. Esa es la posición en la que se coloca el elemento en el otro array, y así hasta que ordena todos los del subarray original. Luego, toma el arreglo que quedó ordenado por unidades, y repite ahora por decenas, así hasta llegar a la cantidad de valores posicionales más alta que tengan los elementos del arreglo.

