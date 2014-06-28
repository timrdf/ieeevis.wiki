At http://ieeevis.tw.rpi.edu/sparql, against http://ieeevis.tw.rpi.edu/graph/http/ieeevis.tw.rpi.edu/source/ieeevis-tw-rpi-edu/dataset/hcil-va-benchmark-tool-usage/version/2014-Jun-27.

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

Tally of tool usage by submission type (MC1, 2, 3, Grand Challenge, pre-MC) ([results](http://ieeevis.tw.rpi.edu/sparql?default-graph-uri=&query=prefix+prov%3A++%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fprov%23%3E%0D%0Aprefix+usage%3A+%3Chttp%3A%2F%2Fieeevis.tw.rpi.edu%2Fsource%2Fieeevis-tw-rpi-edu%2Fdataset%2Fhcil-va-benchmark-tool-usage%2Fvocab%2F%3E%0D%0A%0D%0Aselect+%3Ftool+%3Ftype+%28count%28%3Fsubmission%29+as+%3Fcount%29%0D%0Awhere+%7B%0D%0A++graph+%3Chttp%3A%2F%2Fieeevis.tw.rpi.edu%2Fsource%2Fieeevis-tw-rpi-edu%2Fdataset%2Fhcil-va-benchmark-tool-usage%2Fversion%2F2014-Jun-27%3E+%7B+%0D%0A++++%3Fsubmission+prov%3AwasDerivedFrom+%3Ftool+.%0D%0A++++optional+%7B+%3Fsubmission+a+%3Ftype+%7D%0D%0A++++%3Ftool+a+usage%3ATool+.%0D%0A++%7D%0D%0A%7D%0D%0Agroup+by+%3Ftool+%3Ftype%0D%0Aorder+by+desc%28%3Fcount%29&format=text%2Fhtml&timeout=0&debug=on))

```
prefix prov:  <http://www.w3.org/ns/prov#>
prefix usage: <http://ieeevis.tw.rpi.edu/source/ieeevis-tw-rpi-edu/dataset/hcil-va-benchmark-tool-usage/vocab/>

select ?tool ?type (count(?submission) as ?count)
where {
  graph <http://ieeevis.tw.rpi.edu/source/ieeevis-tw-rpi-edu/dataset/hcil-va-benchmark-tool-usage/version/2014-Jun-27> { 
    ?submission prov:wasDerivedFrom ?tool .
    optional { ?submission a ?type }
    ?tool a usage:Tool .
  }
}
group by ?tool ?type
order by desc(?count)
```

Number of tools that each submission used ([results](http://ieeevis.tw.rpi.edu/sparql?default-graph-uri=&query=prefix+prov%3A++%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fprov%23%3E%0D%0Aprefix+usage%3A+%3Chttp%3A%2F%2Fieeevis.tw.rpi.edu%2Fsource%2Fieeevis-tw-rpi-edu%2Fdataset%2Fhcil-va-benchmark-tool-usage%2Fvocab%2F%3E%0D%0A%0D%0Aselect+%3Fsubmission+%28count%28%3Ftool%29+as+%3Fcount%29%0D%0Awhere+%7B%0D%0A++graph+%3Chttp%3A%2F%2Fieeevis.tw.rpi.edu%2Fsource%2Fieeevis-tw-rpi-edu%2Fdataset%2Fhcil-va-benchmark-tool-usage%2Fversion%2F2014-Jun-27%3E+%7B+%0D%0A++++%3Fsubmission+prov%3AwasDerivedFrom+%3Ftool+.%0D%0A++++%3Ftool+a+usage%3ATool+.%0D%0A++%7D%0D%0A%7D%0D%0Agroup+by+%3Fsubmission%0D%0Aorder+by+desc%28%3Fcount%29&format=text%2Fhtml&timeout=0&debug=on)):

```
prefix prov:  <http://www.w3.org/ns/prov#>
prefix usage: <http://ieeevis.tw.rpi.edu/source/ieeevis-tw-rpi-edu/dataset/hcil-va-benchmark-tool-usage/vocab/>

select ?submission (count(?tool) as ?count)
where {
  graph <http://ieeevis.tw.rpi.edu/source/ieeevis-tw-rpi-edu/dataset/hcil-va-benchmark-tool-usage/version/2014-Jun-27> { 
    ?submission prov:wasDerivedFrom ?tool .
    ?tool a usage:Tool .
  }
}
group by ?submission
order by desc(?count)
```

For only the MC1 and pre-MC submissions:

```
prefix prov:  <http://www.w3.org/ns/prov#>
prefix usage: <http://ieeevis.tw.rpi.edu/source/ieeevis-tw-rpi-edu/dataset/hcil-va-benchmark-tool-usage/vocab/>

select ?submission (count(?tool) as ?count)
where {
  graph <http://ieeevis.tw.rpi.edu/source/ieeevis-tw-rpi-edu/dataset/hcil-va-benchmark-tool-usage/version/2014-Jun-27> { 
    ?submission a ?type;
       prov:wasDerivedFrom ?tool .
    filter(# InfoVisSubmission
           # Grand_ChallengeSubmission
           ?type = usage:MiniChallenge1Submission || 
           ?type = usage:MiniChallenge2Submission ||
           ?type = usage:MiniChallenge3Submission || 
           ?type = usage:MiniChallenge4Submission ||
           ?type = usage:VASTSubmission)
    ?tool a usage:Tool .
  }
}
group by ?submission
order by desc(?count)
```