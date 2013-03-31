### What is first

### What we will cover

### Let's get to it!

We want to find out that [ScenarioPaperopencodingcleancopy.txt.xml.ttl.graffle](http://ieeevis.tw.rpi.edu/source/datahub.io/file/vis-seven-scenarios-codings/version/2013-Mar-08/manual/ScenarioPaperopencodingcleancopy.txt.xml.ttl.graffle) exists by executing the following query at http://ieeevis.tw.rpi.edu/sparql ([results](http://ieeevis.tw.rpi.edu/sparql?default-graph-uri=&query=prefix+nfo%3A+%3Chttp%3A%2F%2Fwww.semanticdesktop.org%2Fontologies%2Fnfo%2F%23%3E%0D%0Aprefix+vsr%3A+%3Chttp%3A%2F%2Fpurl.org%2Ftwc%2Fvocab%2Fvsr%23%3E%0D%0A%0D%0Aselect+distinct+%3Ffile%0D%0Awhere+%7B%0D%0A++%3Ffile+a+vsr%3AGraphic%2C+nfo%3AFileDataObject+.%0D%0A%7D&format=text%2Fhtml&timeout=0&debug=on)):

```
prefix nfo: <http://www.semanticdesktop.org/ontologies/nfo/#>
prefix vsr: <http://purl.org/twc/vocab/vsr#>

select distinct ?file
where {
  ?file a vsr:Graphic, nfo:FileDataObject .
}
```

The document is published by running `cr-ln-to-www-root.sh manual/ScenarioPaperopencodingcleancopy.txt.xml.ttl.graffle ` from `source/datahub.io/vis-seven-scenarios-codings/version/2013-Mar-08`.

`manual/ScenarioPaperopencodingcleancopy.txt.xml.ttl.graffle.prov.ttl` should contain:

```
http://ieeevis.tw.rpi.edu/source/datahub.io/file/vis-seven-scenarios-codings/version/2013-Mar-08/manual/ScenarioPaperopencodingcleancopy.txt.xml.ttl.graffle
   a vsr:Graphic, nfo:FileDataObject;
.
```


```
RAW RDF conversion (a void:Dataset with void:dataDump):
  http://base-uri.org/source/SSS/dataset/DDD/version/VVV/conversion/raw

Enhanced RDF conversion(s) (void:Datasets with void:dataDump):
  http://base-uri.org/source/SSS/dataset/DDD/version/VVV/conversion/enhancement/1
  http://base-uri.org/source/SSS/dataset/DDD/version/VVV/conversion/enhancement/2

Visualization(s) (dcat:Dataset with dcat:distribution [ dcat:downloadURL ])
  http://base-uri.org/source/SSS/dataset/DDD/version/VVV/visualization/1
  http://base-uri.org/source/SSS/dataset/DDD/version/VVV/visualization/2
```

We want `ieeevis@ieeevis:~/prizms/ieeevis/data/source/ieeevis-tw-rpi-edu/lam-2012-evaluations-2-categories/version/2013-Mar-21/source/lodspeakr-basic-menu.svg` (which was svg-crow-bar'd from http://ieeevis.tw.rpi.edu/lam-2012-evaluations-2-categories) available at http://ieeevis.tw.rpi.edu/source/ieeevis-tw-rpi-edu/file/lam-2012-evaluations-2-categories/version/2013-Mar-21/source/lodspeakr-basic-menu.svg and findable with the same query above.

* `cr-ln-to-www-root.sh source/lodspeakr-basic-menu.svg` will publish it, but not with enough metadata.
* `justify.sh http://ieeevis.tw.rpi.edu/lam-2012-evaluations-2-categories source/lodspeakr-
basic-menu.svg svg-crowbar` with tie the graphic file to wasDerivedFrom the web page (saved into `lodspeakr-basic-menu.svg.pml.ttl`).
* `a-graphic.sh source/lodspeakr-basic-menu.svg` asserts `<lodspeakr-basic-menu.svg> a vsr:Graphic .`

Creating a new dataset by querying for all graphics, deref them:
* `lebot@ieeevis:~/prizms/ieeevis/data/source$ vsr-semantic-graphic-search.sh cr:auto`

### What is next

* Alvaro did [some stuff](http://opendatav.is/dataset/554341731136f5ccb4d38b6471a64233.html) a while ago.