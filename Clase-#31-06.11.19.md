Actividad 4
______________________________________________________________

graph algoritm 
Warshall (matriz de adyasencia) dirigido
averigua una ruta entre nodos aunque no sean adyasentes
la diagonal se pone un 1 
no busca la ruta mas corta ni la mejor, solo si existe una ruta

# Arboles de expansion minima:

Cualquier arco (v,w) de un grafo no dirigido, una forma de ver si todo el grafo esta conectado
en un grafo pueden exister varios.
si el grafo tiene n vertices yo voy a tener en mi arbol n-1 aristas
si  add un arista a ese arbol, causo un ciclo, por eso es un arbol de expansion minima
si logro que todos los vertices del grafo aparezcan en el grafo, este seria un grafo conectado
so este algoritmo consiste en que me den un grafo no difigido y ver si es un grafo conectado
solo hay una manera de ir de un nodo a otro

arboles de expansion minima
con prim:
se arma el arbol conforme se agrega informacion
con kruskal:
las ordena de menor a mayor, segun pesos
mantiene un conjunto de arboles, al final se vuelven uno solo.


