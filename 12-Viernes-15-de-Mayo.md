Empezamos con un repaso en _Kahoot_.
## Listas
Vimos el código para un método `deleteFirst()` que elimina el elemento a la cabeza de la lista, y lo devuelve. También vimos el método de `displayList()` utilizado para imprimir en consola los contenidos de la lista, y el método `find()` que recibe un valor para recorrer la lista buscándolo en los nodos y retornar el nodo si está en la lista.
Vimos una variación de `delete()`, que utiliza un elemento en sus parámetros para buscarlo y removerlo de la lista.

### Lista Doblemente Finalizada
Tiene un atributo `last`, que es una referencia al último elemento.

### Lista Doblemente Enlazada
permite recorrerla en dos sentidos, sus nodos tienen dos referencias: `next` y `previous`.
Vimos métodos como `insertFirst()`, `insert()`, con los nuevos manejos de referencias.

### Lista Circular
estas dejan de ser lineales, porque el último elemento mantiene una referencia al primero, permitiendo recorrerla desde cualquier nodo.