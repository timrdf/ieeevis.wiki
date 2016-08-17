Most IEEE VAST challenges are part of the [[Visual Analytics Benchmark Repository]].

http://vacommunity.org/ieeevpg/viscontest/2016/


### Query dump

```
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX prov:    <http://www.w3.org/ns/prov#>

SELECT DISTINCT ?o
WHERE {
  GRAPH <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/visual-analytics-benchmark-repository/version/wget> { 
    <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/visual-analytics-benchmark-repository/infovis2006>
    a <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/visual-analytics-benchmark-repository/vocab/BenchmarkGroup>;
    dcterms:hasPart ?benchmark .
    ?benchmark prov:wasAttributedTo ?team .
    ?team ?p ?o .
  }
}  
```

```
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX foaf:    <http://xmlns.com/foaf/0.1/>
PREFIX prov:    <http://www.w3.org/ns/prov#>

SELECT DISTINCT ?entry
WHERE {
  GRAPH <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/visual-analytics-benchmark-repository/version/wget> { 
    <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/visual-analytics-benchmark-repository/infovis2006>
    a <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/visual-analytics-benchmark-repository/vocab/BenchmarkGroup>;
    dcterms:hasPart ?benchmark .
    ?benchmark prov:hadDerivation ?entry 
  }
}  
```


```
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX prov:    <http://www.w3.org/ns/prov#>

SELECT DISTINCT ?team
WHERE {
  GRAPH <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/visual-analytics-benchmark-repository/version/wget> { 
    <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/visual-analytics-benchmark-repository/infovis2004>
    a <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/visual-analytics-benchmark-repository/vocab/BenchmarkGroup>;
    dcterms:hasPart ?benchmark .
    ?benchmark prov:wasAttributedTo ?team .
  }
}  
```

```
prefix vabr: <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/visual-analytics-benchmark-repository/vocab/>

SELECT DISTINCT ?group
WHERE {
  GRAPH <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/visual-analytics-benchmark-repository/version/wget> { 
    ?group a vabr:BenchmarkGroup
  }
}
```