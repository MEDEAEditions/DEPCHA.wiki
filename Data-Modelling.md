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
