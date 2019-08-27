# %____Patrones creacionales____%

**Singleton:** se asegura que exista un punto de acceso local, solo se puede 
acceder al sistema desde una entrada. Una clase. con un metodo, donde 
singleton trabaja "if instancia == null" accesa else mandelo a la 
instancia ya creada. {buscar como se usa singleton}

**Abstract factory:** probeer una interfaz para crear familias relacionadas
mediante la especificacion de clases completas. lineas de esablaje de 
una sola fabrica. Aplica cuando un sistema necesita multiples familias 
de productos.


## 		@____Patrones estructurales____@

**Facate:** establece una interaz unica de alto nivel para un conjunto de 
interfaces en un sistema complejo.(Simplificacion). desacopla al cliente
de la clase.
acoplamineto( dependecia entre modulos)
coecion(alta relacion entre modulo(un mismo obejtivo))

**Adapter:** crea una conexionnentre dos clases, que no puede que 
se comuniquen.

## 		+______Patrones de comportamiento______+

## Observer: aplica cuando hay obejtos que dependan de otro objeto.
El sujeto [puede tener muchos abserver, estos no saben de la existencia
de otros de su mismo tipo


## 		&&&&Patrones de Arquitectura&&&&&

Arquitectura son las tecnologias que se usan en la solucion de prolemas

MVC divide al sistema en 3 partes:

Modelo, pista, controlador

