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


## Acciones complejas
Permiten la ejecución de acciones que iteren e invoquen de manera jerárquica a otras (acción hija). En nuestro caso implementaremos el recorrido de una lista o combo, seleccionando un elemento y llamando a la acción hija una vez realizado. 

Para permitir la notificación a acciones de nivel superior de ciertos eventos se utilizan excepciones:
* Indicar que hemos terminado de procesar elementos pero no hemos vuelto a pagina anterior (class excepcionFinSinVolver)
* Indicar que no hemos terminado de procesar elementos y no hemos vuelto a pagina anterior (class excepcionVolverSinFin).

Para permitir el almacenamiento del estado actual (punto donde nos encontrábamos en nuestro recorrido -de la combo por ejemplo) y en caso de error partir de ese punto y no del inicio, se incluye la clase estado (class estado)  

## Accion iterador de combo (class accionIteradorSelect(accionJerarquica))

Esta acción recibe un localizador de una combo, acciónhija a ejecutar y va seleccionando cada elemento de la combo y llama a la acción hija. Incluyendo las siguientes funcionalidades adicionales: 

* Trata las excepciones antes expuestas, y en caso de tener una acción primera la llama al iniciar el proceso y al recibir una excepción de las antes expuestas.

* Mantiene el elemento último tratado en un estado, de forma que si es relanzada partirá de dicho punto (esto permite relanzar en excepciones no controladas-tolerancia a fallos).Se ha implementado para que funciones dentro del proceso, podría ampliarse con estado persistente.

* Permite identificar limite inferior y superior de elementos a tratar en la combo (como si de una lista se tratara).   

