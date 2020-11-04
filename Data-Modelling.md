### Table of Contents  
[How to Bookkeep](#HowtoBookkeep)  

# BK-Ontology

[gams.uni-graz.at/o:depcha.bookkeeping](gams.uni-graz.at/o:depcha.bookkeeping)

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
## bk:DataSet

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
  <bk:DataSet rdf:about="https://gams.uni-graz.at/o:depcha.wheaton.1#1828">
    <bk:date>1828</bk:date>
    <gams:isMemberOfCollection rdf:resource="https://gams.uni-graz.at/context:depcha.wheaton"/>
    <bk:income>330</bk:income>
    <bk:expense>0</bk:expense>
    <bk:unit>dollar</bk:unit>
    <bk:subDataSet>
      <bk:DataSet rdf:about="https://gams.uni-graz.at/o:depcha.wheaton.1#1828_pers_WCDH255">
        <bk:name>Asa Danforth</bk:name>
        <bk:income>10</bk:income>
        <bk:expense>0</bk:expense>
        <bk:unit>dollar</bk:unit>
      </bk:DataSet>
    </bk:subDataSet>
    <bk:subDataSet>
      <bk:DataSet rdf:about="https://gams.uni-graz.at/o:depcha.wheaton.1#1828_pers_WCDH276">
        <bk:name>Derius Drake</bk:name>
        <bk:income>5.5</bk:income>
        <bk:expense>0</bk:expense>
        <bk:unit>dollar</bk:unit>
      </bk:DataSet>
    </bk:subDataSet>
  </bk:DataSet>
```
