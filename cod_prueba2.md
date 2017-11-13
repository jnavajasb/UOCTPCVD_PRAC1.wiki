# Obtención datos CIGNA (prueba2.py)
Este es un programa principal con su metodo main que obtiene los datos. Se procederá a describir como funciona, luego métodos principales y por último como se utiliza.  

***
## Proceso para la obtención de datos 
***

 En este caso el robot navega en la web de CIGNA (http://www.cignasalud.es/directorio_medico/es).
 Los pasos a realizar son los siguientes:
1. Navegamos a la pagina indicada y seleccionamos en la combo la opción de aún no soy cliente.
2. Seleccionamos de la combo de provincias el elemento correspondiente (si se ha terminado niveles inferiores el siguiente,sino el actual; en caso de no haber mas elementos finaliza).
3. Seleccionamos de la combo de especialidades el elemento correspondiente (si se ha terminado niveles inferiores el siguiente,sino el actual; en caso de no haber mas elementos finaliza).
4. Pulsamos boton buscar.
5. Tras ejecutar la petición aparece un listado on 5 elementos, pero inspeccionando la página se ve que está el conjunto de resultados oculto (la paginación no realiza peticiones, simplemente muestra/oculta). Se procede a obtener los valores relevantes a partir de atributos de los objetos HTML.    
6. Tras almacenar los resultados indicamos hemos procesado elementos y volvemos al punto 1. 

 Para realizar dicha funcionalidad se utiliza la librería de utillweb desarrollada basada en selenium. Se le dota de tolerancia a fallos relanzando el proceso en caso de errores. 
   
***
## Funciones/clases principales
***
### class accionInicial
Realiza el punto 1
### class tratarListadoAccion
Realiza el punto 4 y 5
### class midict
Diccionario para almacenar datos eliminando espacios, tabuladores...


### main
La función main se divide en cuatro bloques principales:
* Definición de argumentos en linea. 
* Creacion de los objetos de navegacion:

* Bucles de peticiones.  
* Posproceso y escritura a disco. En este punto procesa las listas incluyendo los parámetros de petición como campos ESTADO1 y ESTADO2 en cada elemento y convirtiendolos en diccionarios planos (tienen niveles de anidamiento). Esto lo realiza con los métodos  procesaElem y _procesaElem2 (escribiendo finalmente con librería unicodecsv.

 Adicionalmente se había incluido método que obtenía lista de especialidades mediante selenium, pero no se ha conseguido funcione.
 
***
## Invocación
***
Se invocará pasándole como parámetro en linea el fichero de salida (sino escribira a e:\output.csv).
ython prueba2.py c:\salida.csv