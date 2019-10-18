*Clase justificada*

Rotación doble: left-right y right-left

Arboles Splay: Es una implementación más eficiente que un árbol binario de búsqueda. Es un árbol especial que trata de reducir el tiempo de acceso.

¿Qué es splay?: Extender hacia arriba. Cuando un nodo es consultado se reorganiza dejando el nodo como la raíz. Es decir los nodos más frecuentes están en la parte más alta del árbol. 3 tipos de rotaciones, Zig, Zig-Zag, Zig-Zig.

Zig: Es una rotación simple del árbol del ALV tratando de llevar la X a la raíz del arból, Zig= left left y Zag= right-right

Zig-Zag: X es hjo de P y P es hijo de G; X es hijo derecho y P es hijo izquierdo(Tiene que cumplirse esta condición) Con esto se hace una doble rotación como la de los arboles AVL. ZigZag=left-right y ZagZig=right-left.

Zig Zig: El Nodo P y X y ambos son hijos izquierdos o ambos son hijos derechos

Operaciones del árbol Splay:

Inserción: Se inserta abajo del árbol y se empiezan hacer rotaciones hasta que se convierta en la raíz.

Buscar: Si la búsqueda es satisfactoria el nodo encontrado es la raíz y si no es satisfactoria la raíz es el ultimo nodo con el que se comparó

FindMin and Findmax: Una vez si aplique el find min o find max ese que se encuentra se convierte en la raíz.

DeleteMin: Ejecute el find min y una vez que pase a ser raíz utilice el hijo derecho como la nueva raíz

DeleteMax: Ejecute un find max y una vez que el pase a ser raíz utilice el hijo izquierdo como la nueva raíz. e

Remove: Acceda el nodo que se quiere eliminar y llévelo a la raíz y elimine la raíz, quedan 2 subarboles y aplique find max, al quedar sin hijo al lado derecho y agarrar el otro subárbol y péguelo como hijo del subárbol que no tiene hijo derecho.