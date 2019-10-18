# Estructuras de Datos gerarquicas

## Arbol: 
Estructura fundamental en programacion, estructura de almacenanmiento, combina las ventajas de las listas enlazadas y los arreglos ordenados.

Un arbol consiste en nodos conectados por aristas, los nodos en un arbol almacenan referencias y almacenan datos.

Existen varios arboles:
*Binarios
*Heap
*AVL
*Splay
*B, B+, B*
*Expression thress
*Arboles n-arios

Los arboles se guardan en un sistema de archivos

Estan hechos para facilitar la busqueda, en las bases de datos se guaran como arboles b.

Otras aplicacionde arboles:

algoritmos de compresion
compiladores

### Utilizacion de los arboles

- Recorrer:ir de un nodo a otro,lo que me permite ir de uno a otro son las rutas.
- Raiz: solo puede tener una raiz, el tope del arbol.
- Cualquier nodo menos la raiz: tiene una unica arista, esto nos quiere decir que cada nodo tiene un solo padre
- Cuando un nodo no tiene hijos, lineas hacia abajo, se le llama hoja
- los nodos que tienen el mismo padre se llaman nodos hermanos
- el largo de una ruta, la cantidad de aristas en rutas
- profundidad de un nodo, el largo de la ruta unica del nodo raiz hacia cualquier nodo. (la profundidad de la raiz siempre es cero).
- Altura de un nodo: el largo de la ruta mas larga de un nodo hacia las hojas, o sea de abajo hacia arriba.
- Cuando un nodo es visitado: cuando realizo una operacion sobre el nodo, asi se consultar, pasar por uno no cuenta.
- recorrer el arbol es visitar todos y cada uno de sus nodo.

### Arbol binario:

Si tiene a lo sumo dos hijos, hijo iz e hijo derecho.

Si el hijo iz es menor que el nodo padre, y el nodo derecho sea mayor que el padre, se habla de un arbolbinario de busqueda.

Un arbol desbalanceado es un arbol que tiene mas de dos niveles de un lado.

La manera mas comun de implementar arbol binario de busqueda, usamos memoria dinamica(listas).

### Operaciones en los arboles binarios de busqueda:
retorna boolean 

Insertar: voy haciendo la operacion de contiene, hasta llegar a null