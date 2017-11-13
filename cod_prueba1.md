# Obtención datos AEGON (prueba1.py)
Este es un programa principal con su metodo main que obtiene los datos. Se procederá a describir como funciona, luego métodos principales y por último como se utiliza.  

***
## Proceso para la obtención de datos 
***
Se realizo una investigación utilizando las utilidades de desarrollo de Chrome para detectar como funcionaba el cuadro medico https://www.aegon.es/cuadro-medico (se inspecciono peticiones web...) y se detecto lo siguiente:
* realizaba una petición AJAX POST a la url https://www.aegon.es/cuadro-medico?p_p_id=aegonmedicalsearch_WAR_aegonmedicalsearchportlet&p_p_lifecycle=2&p_p_state=normal&p_p_mode=view&p_p_cacheability=cacheLevelPage&p_p_col_id=column-1&p_p_col_count=1
* dicha petición devolvía un JSON donde los campos medicos estaban en una lista dentro de los campos RES->R.
* en dicha petición además de otros parámetros se incluían los siguientes campos:
  - Campo de cadena de búsqueda : _aegonmedicalsearch_WAR_aegonmedicalsearchportlet_searchTerms
  - Campo de paginación (por defecto da los 100 primeros, luego darle indice primero) : _aegonmedicalsearch_WAR_aegonmedicalsearchportlet_pageIndex
  - Campo de especialidad : _aegonmedicalsearch_WAR_aegonmedicalsearchportlet_especialida   

Por ello, se simulo la petición (incluyendo los mismos campos de header y POST) y tras múltiples pruebas jugando con la librería httplib se consiguió realizar la solicitud.

 El proceso realiza los siguientes bucles:
* Por especialidad. Se ha intentado obtener lista de especialidades de la combo y usarla, pero ha dado problemas por encoding y de principio se deja vacio (mirese métodos de lanzamiento)
* Por términos de búsqueda. De principio busca por cada una de las vocales : a , e ,i ,o, u (creemos esto cubre todo el conjunto de datos).
* Paginas: De principio intenta hasta la página 20 (2000 resultados).

El proceso intenta cada petición un mínimo de 5 veces.

***
## Funciones principales
***
### main
La función main se divide en cuatro bloques principales:
* Definición de argumentos en linea. 
* Inicialización de valores. Se establecen valores de los header y parametros de la petición HTTP. 
* Bucles de peticiones. Cambia parametros y realiza peticiones mediante clase navegador1 de utilWeb. Almacena los resultados (tras procesar el JSON y acceder a RES->R) en listas dentro de un diccionario por parámetros de petición. 
* Posproceso y escritura a disco. En este punto procesa las listas incluyendo los parámetros de petición como campos ESTADO1 y ESTADO2 en cada elemento y convirtiendolos en diccionarios planos (tienen niveles de anidamiento). Esto lo realiza con los métodos  procesaElem y _procesaElem2 (escribiendo finalmente con librería unicodecsv.

 Adicionalmente se había incluido método que obtenía lista de especialidades mediante selenium, pero no se ha conseguido funcione.
 
***
## Invocación
***
Se invocará pasándole como parámetro en linea el fichero de salida (sino escribira a e:\output.csv).
ython prueba2.py c:\salida.csv