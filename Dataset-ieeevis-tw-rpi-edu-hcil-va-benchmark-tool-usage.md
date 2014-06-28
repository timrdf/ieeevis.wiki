At http://ieeevis.tw.rpi.edu/sparql

[50](http://ieeevis.tw.rpi.edu/sparql?default-graph-uri=&query=PREFIX+prov%3A+%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fprov%23%3E%0D%0Aprefix+usage%3A+%3Chttp%3A%2F%2Fieeevis.tw.rpi.edu%2Fsource%2Fieeevis-tw-rpi-edu%2Fdataset%2Fhcil-va-benchmark-tool-usage%2Fvocab%2F%3E%0D%0A%0D%0ASELECT+count%28DISTINCT+%3Fhcil%29%0D%0AWHERE+%7B%0D%0A++GRAPH+%3Chttp%3A%2F%2Fieeevis.tw.rpi.edu%2Fsource%2Fieeevis-tw-rpi-edu%2Fdataset%2Fhcil-va-benchmark-tool-usage%2Fversion%2F2014-Jun-27%3E+%7B+%0D%0A++++%3Fsubmission+prov%3AhadDerivation+%3Ferror%3B+prov%3AspecializationOf+%3Fhcil+.%0D%0A++++%3Ferror+a+usage%3AError+.%0D%0A++%7D%0D%0A%7D&format=text%2Fhtml&timeout=0&debug=on) of [344](http://ieeevis.tw.rpi.edu/sparql?default-graph-uri=&query=PREFIX+prov%3A+%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fprov%23%3E%0D%0Aprefix+usage%3A+%3Chttp%3A%2F%2Fieeevis.tw.rpi.edu%2Fsource%2Fieeevis-tw-rpi-edu%2Fdataset%2Fhcil-va-benchmark-tool-usage%2Fvocab%2F%3E%0D%0A%0D%0ASELECT+count%28DISTINCT+%3Fhcil%29%0D%0AWHERE+%7B%0D%0A++GRAPH+%3Chttp%3A%2F%2Fieeevis.tw.rpi.edu%2Fsource%2Fieeevis-tw-rpi-edu%2Fdataset%2Fhcil-va-benchmark-tool-usage%2Fversion%2F2014-Jun-27%3E+%7B+%0D%0A++++%3Fsubmission+prov%3AspecializationOf+%3Fhcil+.%0D%0A++%7D%0D%0A%7D&format=text%2Fhtml&timeout=0&debug=on) submissions couldn't be coded b/c they 403:

```
PREFIX prov: <http://www.w3.org/ns/prov#>
prefix usage: <http://ieeevis.tw.rpi.edu/source/ieeevis-tw-rpi-edu/dataset/hcil-va-benchmark-tool-usage/vocab/>

SELECT DISTINCT ?hcil ?error
WHERE {
  GRAPH <http://ieeevis.tw.rpi.edu/source/ieeevis-tw-rpi-edu/dataset/hcil-va-benchmark-tool-usage/version/2014-Jun-27> { 
    ?submission prov:hadDerivation ?error; prov:specializationOf ?hcil .
    ?error a usage:Error .
  }
}
order by ?submission ?error
```

[434](http://ieeevis.tw.rpi.edu/sparql?default-graph-uri=&query=prefix+prov%3A++%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fprov%23%3E%0D%0Aprefix+usage%3A+%3Chttp%3A%2F%2Fieeevis.tw.rpi.edu%2Fsource%2Fieeevis-tw-rpi-edu%2Fdataset%2Fhcil-va-benchmark-tool-usage%2Fvocab%2F%3E%0D%0A%0D%0Aselect+count%28distinct+%3Ftool%29%0D%0AWHERE+%7B%0D%0A++GRAPH+%3Chttp%3A%2F%2Fieeevis.tw.rpi.edu%2Fsource%2Fieeevis-tw-rpi-edu%2Fdataset%2Fhcil-va-benchmark-tool-usage%2Fversion%2F2014-Jun-27%3E+%7B+%0D%0A++++%3Fsubmission+prov%3AwasDerivedFrom+%3Ftool+.%0D%0A++++%3Ftool+a+usage%3ATool+.%0D%0A++%7D%0D%0A%7D&format=text%2Fhtml&timeout=0&debug=on) tools used.
