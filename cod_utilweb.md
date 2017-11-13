# Librería Funcionalidades comunes (utilWeb.py)
En este código se han agrupado las funcionalidades comunes en clases. Se ha realizado un navegador sencillo para el primer caso (AEGON) y un conjunto de utilidades para el segundo (CIGNA)
Se procede a hacer una descripción de las mismas:
***
## Navegador sencillo (class navegador1)
***
Permite realizar una petición web (en este caso post) devolviendo el contenido (en texto). Utiliza libreria httplib.
***
## Libreria avanzada
***
Partiendo de la librería de selenium se han desarrollado las siguientes elementos:

## Localizador
Se abstrae el concepto de localizar un elemento del árbol DOM.Se realiza así para poder pasar un elemento a acciones sin estar ligado a que la página esté cargada (se mantendría referencia a un objeto que se crea/Destruye al navegar) .
 Se crea una clase abstracta base y se realizan dos clases herederas:

#### Clase abstracta(class localizador)
Recibe un navegador en su construcción, implementa una espera de objetos por defecto y requiere se implemente el método             localizaInterna que deberá devolver un objeto DOM.

#### Implementación localizador
* Por ID (class localizadorID)
* Por filtro CSS  (class localizadorCSS)
 
## Accion
Se abstrae el concepto de realizar una operación (navegar, click en un objeto...). De esta forma se permite una jerarquía de operaciones a realizar (una acción padre llama a una hija...) .
 Se crea una clase abstracta base y se realizan varias clases herederas:

#### Clase abstracta(class accion)
Recibe un navegador en su construcción, implementa una espera por defecto y requiere se implemente el método ejecutarInterna. 

#### Clase abstracta heredera de accion (class accionLoc)
Recibe un localizador ademas del navegador en su construcción.

#### Implementación accion
* Realiza click en objeto pasado (class accionClick)
* Navega a url  (class accionNavegar)
* Ejecuta lista de acciones pasadas en orden  (class accionMultiple)


## Accion jerarquica
 


