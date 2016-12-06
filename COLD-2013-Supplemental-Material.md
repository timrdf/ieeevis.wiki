This page outlines the supplemental material for our [COLD 2013](http://db.uwaterloo.ca/cold2013/) submission, "Content-Preserving Graphics".

* The [demo page](http://ieeevis.tw.rpi.edu/lam-2012-evaluations-2-categories)
* The [paper](https://github.com/timrdf/prizms/raw/master/doc/papers/lebo2013content.pdf) ([ACM entry](http://dl.acm.org/citation.cfm?id=2874359.2874370))
* The [slides](http://bit.ly/lebo-cold-2013-slides)

### Data site

* http://ieeevis.tw.rpi.edu hosts the data and demos described in the paper.

### Content-Preserving Graphics

The following content-preserving graphics enable *ex situ* repurposing, i.e. analysts can create new graphics to answer questions that may not have been anticipated by the original author -- even when the graphic is detached from its original creation environment (e.g., emailed, etc.).

Replicas of Lam *et al.*'s Figure 1:
* [SVG](http://www.w3.org/Graphics/SVG/) (via [d3.js](http://d3js.org/); [crowbar-able](http://nytimes.github.com/svg-crowbar/)): http://ieeevis.tw.rpi.edu/lam-2012-evaluations-2-categories
* [OmniGraffle](http://www.omnigroup.com/applications/omnigraffle/) (via VSR): [ScenarioPaperopencodingcleancopy.txt.xml.ttl.v6.graffle](http://ieeevis.tw.rpi.edu/source/datahub.io/file/vis-seven-scenarios-codings/version/2013-Mar-08/manual/ScenarioPaperopencodingcleancopy.txt.xml.ttl.v6.graffle) ([on github](https://github.com/timrdf/ieeevis/raw/master/data/source/datahub.io/vis-seven-scenarios-codings/version/2013-Mar-08/manual/ScenarioPaperopencodingcleancopy.txt.xml.ttl.v6.graffle)) 

Replicas of Lam *et al.*'s Figure 2:
* SVG (via d3.js; crowbar-able) http://ieeevis.tw.rpi.edu/lam-2012-evaluations-7-scenarios

#### Novel analyses derived from content-preserving graphics

Mixing Lam's catgorizations with Perer's:
* SVG (via d3.js; crowbar-able) http://ieeevis.tw.rpi.edu/lam-2012-compared-to-perer-2009

Searching graphics according to the entities that they directly or indirectly depict:
* http://ieeevis.tw.rpi.edu/search-graphics/v1/munzner

### Data

* Heidi Lam *et al.* categorized 361 visualization publications into seven evaluation "scenarios".
    * We manually transformed the [flat text file](http://bit.ly/7-vis-scenarios) into [XML](http://datahub.io/dataset/vis-seven-scenarios-codings/resource/e77a5a34-8bc8-4260-a4a9-2b7d6ed91abc).
    * We listed the dataset [on the data hub](http://datahub.io/dataset/vis-seven-scenarios-codings).
* The RDF representation of the paper codings
    * is loaded in the graph named `http://ieeevis.tw.rpi.edu/source/datahub.io/dataset/vis-seven-scenarios-codings/version/2013-Mar-08` in [this SPARQL endpoint](http://ieeevis.tw.rpi.edu/sparql) ([details](http://ieeevis.tw.rpi.edu/graph/http/ieeevis.tw.rpi.edu/source/datahub.io/dataset/vis-seven-scenarios-codings/version/2013-Mar-08));
    * is also available as a [dump file](http://ieeevis.tw.rpi.edu/source/datahub.io/file/vis-seven-scenarios-codings/version/2013-Mar-08/conversion/datahub.io-vis-seven-scenarios-codings-2013-Mar-08.ttl.gz).
* The RDF created by augmenting the content of [ScenarioPaperopencodingcleancopy.txt.xml.ttl.v6.graffle](http://ieeevis.tw.rpi.edu/source/datahub.io/file/vis-seven-scenarios-codings/version/2013-Mar-08/manual/ScenarioPaperopencodingcleancopy.txt.xml.ttl.v6.graffle) according to the technique described in the paper (using the functions `depicts` and `deref`):
    * is in the dataset http://ieeevis.tw.rpi.edu/source/ieeevis-tw-rpi-edu/dataset/lam-2012-evaluations-2-categories/version/2013-Mar-20;
    * is loaded in the graph named `http://ieeevis.tw.rpi.edu/source/ieeevis-tw-rpi-edu/dataset/lam-2012-evaluations-2-categories/version/2013-Mar-20` in [this SPARQL endpoint](http://ieeevis.tw.rpi.edu/sparql) ([details](http://ieeevis.tw.rpi.edu/graph/http/ieeevis.tw.rpi.edu/source/ieeevis-tw-rpi-edu/dataset/lam-2012-evaluations-2-categories/version/2013-Mar-20));
    * is also available as a [dump file](http://ieeevis.tw.rpi.edu/source/ieeevis-tw-rpi-edu/file/lam-2012-evaluations-2-categories/version/2013-Mar-20/conversion/ieeevis-tw-rpi-edu-lam-2012-evaluations-2-categories-2013-Mar-20.ttl.gz).

### Source code

* [ieeevis](https://github.com/timrdf/ieeevis) github repository contains the source code and metadata created for the prototypes and demonstrations in the paper.
    * Specifically, [data/source/datahub.io/vis-seven-scenarios-codings](https://github.com/timrdf/ieeevis/tree/master/data/source/datahub.io/vis-seven-scenarios-codings)
* [vsr](https://github.com/timrdf/vsr/wiki) github repository contains the implementation for Visual Strategies for RDF, which applies declarative visual strategies to arbitrary RDF graphs to create graphics in SVG, GraphML, and OmniGraffle formats (in addition to the [abstract RDF visual description](http://prefix.cc/vsr) within the provenance recording).
* [Prizms](https://github.com/timrdf/prizms) github repository provides the software to drive the http://ieeevis.tw.rpi.edu data site (which includes retrieving, transforming, and publishing the data as Linked Data and human-web pages). 

##### Data transformations

* [This XSL](https://github.com/timrdf/ieeevis/blob/master/data/source/datahub.io/vis-seven-scenarios-codings/src/grddl.xsl) transforms the XML paper codings into RDF/Turtle.
* [vsr2grf.sh](https://github.com/timrdf/vsr/blob/master/src/vsr2grf.sh) is the entry point for invoking VSR to apply a visual strategy to an RDF graph.
* We used [this visual strategy](https://github.com/timrdf/ieeevis/blob/master/data/source/datahub.io/vis-seven-scenarios-codings/src/qb-observations.vsr.xsl) and VSR's engine to [replicate Lam et al.'s Figure 1](http://ieeevis.tw.rpi.edu/source/datahub.io/file/vis-seven-scenarios-codings/version/2013-Mar-08/manual/ScenarioPaperopencodingcleancopy.txt.xml.ttl.v6.graffle).
* [depicts.sh](https://github.com/timrdf/vsr/blob/master/src/depicts.sh) extracts the depiction links from a content-preserving graphic and dereferences all depicted resources to produce an RDF graph (e.g. [dump file](http://ieeevis.tw.rpi.edu/source/ieeevis-tw-rpi-edu/file/lam-2012-evaluations-2-categories/version/2013-Mar-20/conversion/ieeevis-tw-rpi-edu-lam-2012-evaluations-2-categories-2013-Mar-20.ttl.gz) / [named graph](http://ieeevis.tw.rpi.edu/graph/http/ieeevis.tw.rpi.edu/source/ieeevis-tw-rpi-edu/dataset/lam-2012-evaluations-2-categories/version/2013-Mar-20) from [Lam Figure 1 OmniGraffle](http://ieeevis.tw.rpi.edu/source/datahub.io/file/vis-seven-scenarios-codings/version/2013-Mar-08/manual/ScenarioPaperopencodingcleancopy.txt.xml.ttl.v6.graffle)).
    * `depicts.sh -w -od manual source/ScenarioPaperopencodingcleancopy.txt.xml.ttl.v6.graffle 
--start-to --follow sio:has-member dcterms:subject skos:broader skos:broader skos:broader`
* [subject-broader.py](https://github.com/timrdf/DataFAQs/blob/master/services/sadi/bibo/subject-broader.py#L82) materializes the dcterms:subject o skos:broader property chain.

### Example

1) Retrieve the two visualizations into ~/Downloads:

* Save the SVG in the page http://ieeevis.tw.rpi.edu/lam-2012-evaluations-2-categories to a file on your computer: `~/Downloads/lodspeakr-basic-menu.svg` (This can be done with [crowbar](http://nytimes.github.com/svg-crowbar/)) 
* Download [ScenarioPaperopencodingcleancopy.txt.xml.ttl.v6.graffle](http://ieeevis.tw.rpi.edu/source/datahub.io/file/vis-seven-scenarios-codings/version/2013-Mar-08/manual/ScenarioPaperopencodingcleancopy.txt.xml.ttl.v6.graffle) to `~/Downloads/ScenarioPaperopencodingcleancopy.txt.xml.ttl.v6.graffle`

2) [GRDDL](http://www.w3.org/TR/grddl-primer/) the two visualizations to get their abstract visual representation and links back to the underlying data elements. GRDDL looks into each file to find a link to an XSL file, and invokes the XSL with the original file as input. GRDDL returns RDF.

* `grddl.sh ScenarioPaperopencodingcleancopy.txt.xml.ttl.v6.graffle > ScenarioPaperopencodingcleancopy.txt.xml.ttl.v6.graffle.ttl`
* `grddl.sh lodspeakr-basic-menu.svg > lodspeakr-basic-menu.svg.ttl`

Take a peek into each (vsr:originatingVisualForm is a subproperty of prov:specializationOf):

```
<2544>
   a graffle:ShapedGraphic, graffle:Rectangle;
   <http://purl.org/twc/vocab/vsr#depicts> 
      <http://ieeevis.tw.rpi.edu/source/datahub.io/dataset/vis-seven-scenarios-codings/count/2002/process>;
```

The SVG element also depicts the same underlying data element:

```
<graphic/48>
   a vsr:Graphic, svg:rect;
   <http://purl.org/twc/vocab/vsr#depicts> 
      <http://ieeevis.tw.rpi.edu/source/datahub.io/dataset/vis-seven-scenarios-codings/count/2002/process>;
.
```


### Questions at COLD

Audience Q1: Why did you use GRDDL [and not something else]?
* Because we need the graphic files to survive edits in their native format and applications. RDFa can’t survive these kinds of edits because of format-specific serialization libraries.

Audience Q2: Why did you model Graphics as RDF?
* So that we can apply semantic web techniques to study visualization as its own topic domain
Because visualizations are an important source of data usage metadata, and it’s easiest to access that as Linked Data

Audience Q3: Is the code available?
* Yes. Github. Link in paper and on slides.

### Glossary

* XML - eXtensible Markup Language. http://www.w3.org/XML/
* SVG - Scalable Vector Graphics. http://www.w3.org/Graphics/SVG/
* GraphML - GraphML is a comprehensive and easy-to-use file format for graphs. http://graphml.graphdrawing.org/
* URI - Uniform Resource Identifier. http://en.wikipedia.org/wiki/Uniform_resource_identifier
* URL - Uniform Resource Locator. http://en.wikipedia.org/wiki/Uniform_resource_locator
* HTTP - Hypertext Transfer Protocol. http://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol
* IEEE - Institute of Electrical and Electronics Engineers. http://www.ieee.org/
* RDF - Resource Description Framework. http://www.w3.org/TR/REC-rdf-syntax/
* GRDDL - Gleaning Resource Descriptions from Dialects of Languages. http://www.w3.org/TR/grddl-primer/
* MIME - Multipurpose Internet Mail Extensions. http://en.wikipedia.org/wiki/Internet_media_type
* API - Application Programmers Interface. http://en.wikipedia.org/wiki/Application_programming_interface
* PROV-O - The PROVenance interchange Ontology. http://www.w3.org/TR/prov-o/
* OmniGraffle - A diagramming application, and its corresponding file format. vhttp://www.omnigroup.com/products/omnigraffle/
* SIO -  Semanticscience Integrated Ontology https://code.google.com/p/semanticscience/wiki/SIO
* VAST - A visualization venue, part of IEEE VIS http://ieeevis.org/year/2013/info/call-participation/vast-papers
* VSR - Visual Strategies for RDF / Visual Strategies in RDF. https://github.com/timrdf/vsr/wiki
* XSLT - XSL Transformations http://www.w3.org/TR/xslt
* YAGO - A huge semantic knowledge base. http://www.mpi-inf.mpg.de/yago-naga/yago/

### Subsequent work

* [Linked Data Auger](https://github.com/timrdf/vsr/wiki/Linked-Data-Auger) helps address some future work that we described in this paper.