### Table of Contents  
[How to Bookkeep](#HowtoBookkeep)  

# [BK-Ontology](gams.uni-graz.at/o:depcha.bookkeeping)
* [https://gams.uni-graz.at/o:depcha.bookkeeping](https://gams.uni-graz.at/o:depcha.bookkeeping) 

## "Frontend Concepts"

"Frontend Concepts" comprises all concepts an editor is confronted if he/she wants to annotate a document according to the Bookkeeping-Ontology. The "Backend Concepts" are extending it in that way that they store information that can be deducted from the annotation (like bk:DataSet as an aggregation of data)  

## "Backend Concepts"

### bk:DataSet

The class `bk:DataSet` contains aggregated data of a RDF file. Aggregated data is needed for visualizing data. If you want to create a barchart you need the sums of all `bk:Transaction` for a specific `bk:when`.
```
  <bk:DataSet rdf:about="https://gams.uni-graz.at/o:depcha.wheaton.1#1828">
    <bk:date>1828</bk:date>
    <gams:isMemberOfCollection rdf:resource="https://gams.uni-graz.at/context:depcha.wheaton"/>
    <bk:income>330</bk:income>
    <bk:expense>0</bk:expense>
    <bk:unit>dollar</bk:unit>
  </bk:DataSet>
```
* `bk:date`: year of the bk:DataSet
* `gams:isMemberOfCollection`: reference to the RDF file
* `bk:income`:
* `bk:expense`:
* `bk:unit`: the main currency from which all sub-currencies can be derived on the basis of information in teiHeader or JSON input file.

Further `bk:DataSet` contains the information which `bk:Between` are connected to it, including with specific `bk:income` or/and `bk:expense` and its connected `bk:EconomicGood`

```
@prefix bk: <https://gams.uni-graz.at/o:depcha.bookkeeping#> .
@prefix gams: <https://gams.uni-graz.at/o:gams-ontology#> .

<https://gams.uni-graz.at/o:depcha.wheaton.1#1828>
  a bk:DataSet ;
  bk:date "1828" ;
  gams:isMemberOfCollection <https://gams.uni-graz.at/context:depcha.wheaton> ;
  bk:income "330" ;
  bk:expense "0" ;
  bk:unit "dollar" ;
  bk:subDataSet <https://gams.uni-graz.at/o:depcha.wheaton.1#1828_pers_WCDH255>, <https://gams.uni-graz.at/o:depcha.wheaton.1#1828_pers_WCDH276> .

<https://gams.uni-graz.at/o:depcha.wheaton.1#1828_pers_WCDH255>
  a bk:DataSet ;
  bk:between <https://gams.uni-graz.at/context:depcha.wheaton#pers_WCDH255> ;
  bk:income "10" ;
  bk:expense "0" ;
  bk:unit <https://gams.uni-graz.at/o:depcha.wheaton.1#unit_dollars> ;
  bk:commodity <https://gams.uni-graz.at/o:depcha.wheaton.1#commodity.6.1>, <https://gams.uni-graz.at/o:depcha.wheaton.1#commodity.6.2> .

<https://gams.uni-graz.at/o:depcha.wheaton.1#1828_pers_WCDH276>
  a bk:DataSet ;
  bk:between <https://gams.uni-graz.at/context:depcha.wheaton#pers_WCDH276> ;
  bk:income "5.5" ;
  bk:expense "0" ;
  bk:unit <https://gams.uni-graz.at/o:depcha.wheaton.1#unit_dollars> .

```
* you can select all bk:subDataSet/bk:DataSet via bk:between/URI: to get all income and expense of a bk:Between
* bk:commodity sets a reference to all bk:EconomicGood that are transferred in a specific bk:Dataset bk:subDataSet/bk:DataSet
  * ToDo add another bk:subDataSet/bk:DataSet inside to aggregate all bk:EconomicGoods for each bk:Between and each bk:when ? 

### om:Unit   
```
<om:Unit rdf:about="https://gams.uni-graz.at/o:depcha.wheaton.1#dollar">
  <rdfs:label>dollar</rdfs:label>
</om:Unit>
<om:Unit rdf:about="https://gams.uni-graz.at/o:depcha.wheaton.1#unit.1">
  <rdfs:label>bushels</rdfs:label>
</om:Unit>

```
* `tei:unitDecl/tei:unitDef` is mapped to [Ontology of Units of Measure](http://www.ontology-of-units-of-measure.org/resource/om-2/) 
* represent the information about region, date and context necessary to understand a unit.

## Concepts to add and implement

* bk:sum

# BK-Ontology Annotations ~ "How to Bookkeep"

# TEI-Annotation Guidlines 

## Add Images/Facsimiles

* ingest into GAMS --> "Upload Images" && "Create METS datastream"
* METS --> IIIF ([http://glossa.uni-graz.at/archive/objects/o:depcha.washington.42/methods/sdef:IIIF/getMirador](http://glossa.uni-graz.at/archive/objects/o:depcha.washington.42/methods/sdef:IIIF/getMirador))
* all images as .jpg in a single folder (img)

```
<facsimile>
<surface>
    <graphic url="file:///img/LedgerA_L28.jpg" xml:id="IMG.1" mimeType="image/jpeg"/>
  </surface>
  <surface>
    <graphic url="file:///img/LedgerA_R28.jpg" xml:id="IMG.2" mimeType="image/jpeg"/>
  </surface>
</facsimile>

```

Referencing the position of the image with setting a `<pb>` element.

```
<pb facs="IMG.1" n="1" xml:id="DIV.1"/>
<table>
  <row xml:id="wfp_29722" n="1" ana="bk:entry">
    <cell>
      <name ref="11833" ana="bk:to bk:debit">Cash</name>
    </cell>
   </row>
[...]
```