# Proyecto SBC Consulta de Países utilizando SPARQL
_El proyecto es una aplicación movil, que ter permite buscar un pais, y de acuerdo al prefijo [dbo](http://prefix.cc/dbr,dbo,dct,owl,prov,qb,qudt,rdf,rdfs,schema,skos,unit,xsd,sdmx.sparql) puedas saber ciertas características, ademas de visualizar como se ve en tripleta y ver como es la consulta [sparql](https://es.wikipedia.org/wiki/SPARQL), al igual que la bandera del paises que has consultado._

## Autor ✒️

* **Stalin Carrión** 

## Universidad Técnica Particular de Loja📖
Profesor:
* **Phd. Nelson Piedra** 

### Tecnologías utilizadas📋

_Se detallan las herramientas para la creación y uso de la aplicación_
### Virstuoso SPARQL EndPoint
Gracias a la herramienta [Virtuoso](https://dbpedia.org/sparql) se pudo desarrollar las consultas y obtener los resultados de las mismas en formato [JSON](https://www.json.org/json-en.html), gracias a este formato mediante la url proporcionada de esta herramienta se establece una conexión web directamente con DBpedia y con ello una aplicación dinámica. 
### Unity3D
El motor gráfico [Unity ](https://unity.com/es) fue la base del desarrollo en la cual se crea la interfaz de usuario, así como también la programación y funcionalidades que cumple con la ejecución de la aplicación, todo ello mediante el lenguaje de programación [C Sharp](https://es.wikipedia.org/wiki/C_Sharp). y la librería y la librería WWW, .
### Librerías
*  [LitJSON](https://litjson.net/): para la lectura de los datos JSON.
*  [WWW](https://docs.unity3d.com/ScriptReference/WWW-ctor.html): para la conexión web con virtuoso.
### Funcionamiento
* Se escribe el nombre del país que se desea saber la información.
* Escoge que opción quiere buscar de dicho país, con información de como es la palabra en el formato dbo.
* Aparece en forma de tripleta la búsqueda.
* Aparece la bandera de dicho país.
* Aparece la consulta y el resultado SPARQL.
* Puede ver la pagina de la dbpedia del resultado de la consulta.
### Infografía
![Infografía](https://user-images.githubusercontent.com/14815092/89470694-02064480-d742-11ea-88c3-0a364b449f8f.png)