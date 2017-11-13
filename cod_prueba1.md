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
 
***
## Funciones principales
***
Partiendo de la librería de selenium se han desarrollado las siguientes elementos:

***
## Invocacion
***
