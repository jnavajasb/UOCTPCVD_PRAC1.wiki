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
Realiza el punto 4 , 5 y 6
### class midict
Diccionario para almacenar datos eliminando espacios, tabuladores...


### main
La función main se divide en cuatro bloques principales:
* Definición de argumentos en linea. 
* Creacion de los objetos de navegación:
  - Se crean objetos de estado.
  - Se inicializa el driver de chrome que permite la navegación con selenium.
  - Se crean objetos de acciones creando la jerarquia correcta padre/hijo:
     - Accion inical (punto 1)
     - Accion tratar elementos (puntos 4 , 5 y 6)
     - Accion iterarProvincias (punto 2). Esta tiene como accion primera la accion inicial. Se le pasa localizador de la combo de provincias( por ID =edit-provincia--2) y su hija es la acción de iterar Especialidades.
     - Accion iterarEspecialidades (punto 3).Esta o tiene accion primera, se le pasa localizador de la combo de provincias( por ID =edit-especialidad-2) y su hija es la acción de tratar elementos. Salta primer elemento de la lista dado que este es elde todas las especialidades.

* Ejecución.
  Seejecuta laaccion de iterar provincias (la de más alto nivel) dentro de un bucle con tolerancia a fallos al incluir la ejecución dentro de un try/except.   

* Posproceso y escritura a disco. 
 Se escribe la lista de elementos a disco.   

 
***
## Invocación
***
Se invocará pasándole como parámetros en linea:
* el fichero de salida  (sino escribira a e:\output.csv).
* numero de provincia inicial (por defecto la 1 -BARCELONA-, salta la 0 al ser todas las provincias)
* numero de provincia final (por defecto 1000 muy superior al número de provincias)
python prueba2.py c:\salida.csv 1 2 (esto es un ejemplo para obtener datos de barcelona ,primera provincia)