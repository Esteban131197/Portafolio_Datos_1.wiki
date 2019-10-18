### Seguimiento de algoritmos de ordenamiento:

# Radix Sort: trata de descomponer los numeros en digitos y verlos como una mitad.

Radix es la base de un sistema de numeros (ej: 2 base de binario).

Complejidad de NLog2N, como el quick sort, pero usa mas memoria.

### Quick sort:
 mas popular y eficiente en algunos casos, se llama asi mismo recursivamente usando dos arrays

ej:

14 7 3 12 9 11 6 2

Obtengo un pivot, sacando la mitad de mi array (max-min)/2 = pivot

tomo los dos extremos los comparo con  el pivot y de ser necesario los intercambio

Misma complejidad que el Marge Sort, NlogN

### Algoritmos de busqueda

## Binary Search

Solo se pueden aplicar sobre un arreglo ordenado.

Solo una la mitad de arreglo, compara el input con el numero de la mitad y sabe si ir para abajo o parar arriba(iz o de)

Complejidad LogN

## Interpolation Search

Busca un mejor valor de middle, cambia la formula, es lo unico que cambia

middle = low + ((number - array[low])*(high - low))

/ (array[high]-array[low]);

## Hash Search

Mapea un conjunto de datos en uno mas peque;o, trasforma una llave en un indice
aplica la funcion identidad
Es muy rapido

