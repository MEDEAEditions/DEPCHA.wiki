### Table of Contents  
[TOTEI](#TOTEI)  
[TORDF](#TORDF)  

# [TOTEI](https://github.com/chpollin/UVA_DCP/blob/master/DEPCHA/www/gamsdev/www/depcha-TOTEI.xsl)

preprocesses the XML/TEI before ingest

* copy input XML/TEI
* remove all xml:id
* add T0, T1, T2  as xml:id etc. (equal to `<bk:Transaction rdf:about="https://gams.uni-graz.at/o:depcha.washington.27#T1">`)
* replace " in <tei:text> with ' (invalid JSON-result)  

# [TORDF](https://github.com/chpollin/UVA_DCP/blob/master/DEPCHA/www/gamsdev/www/depcha-TORDF.xsl)

takes the preprocessed XML/TEI (TOTEI) and creates RDF triple stored in RDF datastream (http://glossa.uni-graz.at/o:depcha.washington.27/RDF). 

## a