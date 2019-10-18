# Algoritmos de Búsqueda y ordenamiento 
## ¿Qué es un algoritmo?:
 Conjunto ordenado de operaciones sistemáticas que permite hacer un cálculo y hallar la solución de un tipo de problemas. Un algoritmo se puede definir como una secuencia de instrucciones que representan un modelo de solución para determinado tipo de problemas. O bien como un conjunto de instrucciones que realizadas en orden conducen a obtener la solución de un problema. Es un conjunto de instrucciones precisas y finitas que al ejecutarse periten resolver un problema, no deben tener ambigüedad, deben ser efectivas. Cuando se hace un algoritmo debe ser efectivo. Los algoritmos tienen un input y tienen un output. Efectividad cumpla lo que se necesita y la eficiencia que lo haga de la mejor manera. Tiempo y espacio son 2 caracteristicas para comprar algoritmos: Tiempo se habla del cpu, el espacio se habla de la memoria ram, el disco duro. 3 formas de hacer análisis de algoritmos: Empírico: Es el más sencillo, es un benchmark es una comparación que se hace en el mismo ambiente. Simulacional: Es definir casos de prueba que al final se comparan. Se simulan datos. Más profesional pero se hace imposible hacer casos de prueba para todos los flujos de un algoritmo. Analítico: Es un modelo matemático de tiempo y espacio, se puede evaluar considerando todos los posibles escenarios.

El tiempo se asocia con lo que son los ciclos del reloj Instrucción elemental: Las operaciones básicas son instrucciones elementales y se consigue un tiempo llamado T que es una constante. Se analiza algoritmo sabiendo cuantas instrucciones elementales se puede realizar en un tiempo determinado. Aparte de las operaciones aritméticas existen las operaciones de corrimiento y las operaciones de lógica cuando se ejecuten van a durar un tiempo T, también están los jumps que es cuando son returns o llamadas a un método. Las asignaciones también son instrucciones elementales.

 Algoritmos de ordenamiento

Para que se deberían ordenar elementos: Para tener una estructura ordenada al momento de hacer una búsqueda más sencilla.

Existen varios tipos de algoritmos de ordenamientos:

• Selection Sort: (n-1)+(n-2)+(n-3) hasta que llega a 1. Se denotan las comparaciones por n(n-1)/2. Es una notación asintótica o se le llama BigO y se denota por O(n^2) por es la que tiene mayor grado de complejidad.

• Lo más importante de los algoritmos de ordenamiento es saber el tamaño de la lista y lo segundo es el criterio con el cual yo voy a comparar 2 elementos.