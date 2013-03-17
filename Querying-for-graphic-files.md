
`source/datahub.io/vis-seven-scenarios-codings/version/2013-Mar-08`

[ScenarioPaperopencodingcleancopy.txt.xml.ttl.graffle](http://ieeevis.tw.rpi.edu/source/datahub.io/file/vis-seven-scenarios-codings/version/2013-Mar-08/manual/ScenarioPaperopencodingcleancopy.txt.xml.ttl.graffle)

We want to execute the following query at http://ieeevis.tw.rpi.edu/sparql:

```
prefix nfo: <http://www.semanticdesktop.org/ontologies/nfo/#>
prefix vsr: <http://purl.org/twc/vocab/vsr#>

select distinct ?file
where {
  ?file a vsr:Graphic, nfo: FileDataObject .
}
```