# Tipología y ciclo de vida de datos (master UOC): Practica 1. Cuadros médicos
### (Obtención de un conjunto de datos medicos mediante tecnologías de web scraping)
## Autor: Jesús Navajas Briones
![Cuadromedico](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQowzLXO5U7rf0WsIQgJRj1GvLQMK1sVFdWTumUDKfv_6Y8O5tSdw)

### 4. Contexto. 

Me he planteado obtener el conjunto de médicos por especialidades y provincia (al menos) de cuadros médicos de aseguradoras privadas publicadas en web. 

 Creo la principal finalidad es servir para mi aprendizaje dentro del master, por ello he optado por realizar dos programas distintos:

* El primero obtiene los datos mediante una petición sencilla AJAX de la operadora AEGON.  
* El segundo realiza una navegación por la web  de la aseguradora CIGNA.  

### 5. Contenido. 
He obtenido los cuadros médicos de las dos aseguradoras para España, aportando la máxima información obtenida de las misma. Se han obtenido al menos los siguientes campos:    
* Provincia
* Especialidad
* Nombre
* Teléfono
* Dirección (intentando separar código postal y localidad)

 A la hora de utilizar los datos deberá tenerse en cuenta que no se asegura la unicidad de las entradas (si se elimina campo de fecha y hora),ya que:
* los robots actúan con tolerancia a fallos, por lo que si se produce un error podría duplicarse una entrada.  
* en el primer caso(AEGON) se realiza una búsqueda por cada vocal y especialidad, pudiendo aparecer un medico en más de un resultado de búsqueda.  

 Se ofrece una descripción más detallada de las columnas en el punto 10(datasets) y del proceso de obtención en el punto 9(código). 
### 6. Agradecimientos. 
Se agradece a AEGON y CIGNA por el uso que se ha realizado de sus webs:
* https://www.aegon.es
* http://www.cignasalud.es/directorio_medico/es

### 7. Inspiración.
Creo los datos podrían utilizarse en diferentes ámbitos:
* En algún tipo de estudio para ver la cobertura en los distintos territorios españoles.
* Por alguna empresa del sector para compararlo con su cuadro,ya sea en agregados o individualmente.
* Por comparadores de seguros médicos para aportar información adicional sin que tenga que realizar un estudio el propio usuario.

### 8. Licencia.
Tanto los datos como el código se ofrecen para su uso libre bajo CC0: Public Domain License.
Opto por dar completa libertad en su uso dado que el código lo he generado yo (y así lo decido) y la información obtenida es pública.    

### 9. Código.
 Los elementos constituyentes son los siguientes:
* Libreria comun utilWeb [descripcion](cod_utilweb) [fuente](https://github.com/jnavajasb/UOCTPCVD_PRAC1/blob/master/prueba1.py) 
* Obtencion de datos AEGON AJAX prueba1 [descripcion](cod_prueba1) [fuente](https://github.com/jnavajasb/UOCTPCVD_PRAC1/blob/master/utilWeb.py)
* Obtencion de datos CIGNA navegación prueba2 [descripcion](cod_prueba2) [fuente](https://github.com/jnavajasb/UOCTPCVD_PRAC1/blob/master/prueba2.py)

### 10. Datasets.
Se ofrecen los siguientes DATASETS:
* DATASET AEGON [descripcion](ds_aegon)
  - Datos obtenidos el 2017/11/13 buscando por cada vocal:[data](https://github.com/jnavajasb/UOCTPCVD_PRAC1/blob/master/DATASETAEGON.CSV)
* DATASET CIGNA [descripcion](ds_cigna)
  - Datos obtenidos el 2017/11/13 BARCELONA:[data](https://github.com/jnavajasb/UOCTPCVD_PRAC1/blob/master/DATASETCIGNAMAD.csv)
  - Datos obtenidos el 2017/11/13 MADRID:[data](https://github.com/jnavajasb/UOCTPCVD_PRAC1/blob/master/DATASETCIGNAMAD.csv)
  - Datos obtenidos el 2017/11/13 otras provincias 1:[data](https://github.com/jnavajasb/UOCTPCVD_PRAC1/blob/master/DATASETCIGNAAUX1.csv)
  - Datos obtenidos el 2017/11/13 otras provincias 2:[data](https://github.com/jnavajasb/UOCTPCVD_PRAC1/blob/master/DATASETCIGNAAUX2.csv)


