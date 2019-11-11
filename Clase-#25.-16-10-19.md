Quiz 7, actividad 3
__________________________________________________________________________________________
# Arboles tipo HEAP

Heap es un espacio de memoria.
Es un arbol binario que es completo, se implmenta con arreglos, satisfaga la condicion del heap.

Completo: significa que esta completamnete lleno, en el momenro en que encuentre un nodo vacio, ya no hay mas nodos despues de el. Cuando nay uno incompleto ya no hay nada a la derecha ni para abajo.

Arreglos: como si fuera una lista.

Condicion de heap: los nodos llaves siempre son  mayores a los que estan por debajo de el. 

Entre mas alto sea la llave mas prioridad tiene el elemento.

Operacion de eliminar, cuando se elimina, se debe reaordenar de manera de colocar los mayores otra vez siendo padres.

operacion de insertar, buscar el primer espacio disponible, luego vienen los swaps, con el padre, ya que es el unico antecesor que posee, asi hasta llegar a ser raiz.

# Arboles n-arios

Cada nodo puede tener una cantidad cualquiera de hijos.

Referencias como el hijo mas a la izquierda o mas a la derecha y de ahi recorro, esta siendo la unica referencia que posee el nodo padre

Hasta ahora todos los arboles vistos son de memoria principal

B-three estos serian arboles que se almacenan en el disco duro, o almacenamiento externo, el problema radica que en que la velocidad de lectura es menor que la memoria principal