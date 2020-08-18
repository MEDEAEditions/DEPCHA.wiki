### Table of Contents  

[Data View](#DataView)  
[Source View](#SourceView)  
[Facsimile View](#FacsimileView)  

# Data View

## [Data View Context](http://glossa.uni-graz.at/archive/objects/context:depcha.washington/methods/sdef:Context/get?mode=dataview)

Aggregates all data that exists in all objects that are assigned to a context.

* [SPARQL Query](https://github.com/chpollin/UVA_DCP/blob/master/DEPCHA/www/gamsdev/sparql_queries/depcha.data-context.sparql)
* Add conteext PID as param to query object disseminator:
[https://glossa.uni-graz.at/archive/objects/query:depcha.data-context/methods/sdef:Query/getJSON?params=$1|<https://gams.uni-graz.at/context:depcha.washington>](https://glossa.uni-graz.at/archive/objects/query:depcha.data-context/methods/sdef:Query/getJSON?params=$1|<https://gams.uni-graz.at/context:depcha.washington>)
* [dataView.js](https://github.com/chpollin/UVA_DCP/blob/master/DEPCHA/www/gamsdev/www/js/dataView.js)
  * fetch() URL JSON result
  * groupBy `reduce()`
  * define new Map 
    * `// Map(8) { from → "AB01", from_n → "Aalis", to → "P04", to_n → "Philippe", when → "1313", m_type → "Money", quantity → "4, 10", unit → "livres, sous" }`
  * `buildTable()` out of Map
  * define table as [https://datatables.net/](https://datatables.net/)

## Data View Object

Aggregates all data that exists in a single object.

#  [Source View](http://glossa.uni-graz.at/context:depcha.washington)

Represents all objects that are assigned to a context.

# [Edition View](http://glossa.uni-graz.at/o:depcha.washington.27)

Represents the TEI/XML of an object.


# Facsimile View

Represents all Images/Facsimiles of an object in the Mirador Viewer.