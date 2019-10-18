Eliminar un nodo de un arbol binario de busqueda:

es la operacio mas complicada de realizar.
existen tres escenarios:

1) Que sea una hoja, solo se elimina y todo bien.

2) Cuando un nodo tiene un hijo, el abuelo tomo la paternidad del huerfano

3) Cuando un nodo tiene dos hijos, entonces elevo el menor del que quiero eliminar para abajo, y si a su vez este tiene hijos el hijo se vuelve hijo del abuelo

### Actividad para despertarse

Arboles AVL, arbol autobalanceable
Para saber si un arbol es un avl, comparo en nodo hoja del lado derecho con el de lado izquierdo y comparo para saber si tiene el mismo nuemro de aristas 

Factro de balanceo es: la altura del sub arnbol derecho menos la altura del sub arbol izquierdo

Insertar en un avl, puede ser una violacion a su condicion de vbalanceo por lo cual se necesita realizar una rotacion, revisando la ruta reviso los factores de balanceo hasta encontar en afectado

Para el viernes investigar dobles rotaciones en arbol avl