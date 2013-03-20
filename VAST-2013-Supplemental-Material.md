This page introduces the supplemental material for our VAST 2013 submission, "Context-Preserving Graphics".

### Data

* http://bit.ly/7-vis-scenarios is by Heidi Lam et al. and is a flat text file that categorizes 361 visualization publications into seven evaluation "scenarios". This dataset is [listed on CKAN](http://datahub.io/dataset/vis-seven-scenarios-codings)
* We manually transformed the flat text file above into [XML](http://datahub.io/dataset/vis-seven-scenarios-codings/resource/e77a5a34-8bc8-4260-a4a9-2b7d6ed91abc).

### Data transformations

* [This XSL](https://github.com/timrdf/ieeevis/blob/master/data/source/datahub.io/vis-seven-scenarios-codings/src/grddl.xsl) transforms the XML paper codings into RDF/Turtle.