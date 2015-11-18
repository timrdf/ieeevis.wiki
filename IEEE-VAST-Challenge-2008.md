### What is first

This challenge is part of the [[Visual Analytics Benchmark Repository]].

### Let's get to it

All of the queries on this page may be submitted to http://ieeevis.tw.rpi.edu/sparql. The RDF in that SPARQL endpoint was converted from [this csv](https://github.com/timrdf/ieeevis/blob/master/data/source/hcil-cs-umd-edu/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/manual/paraiso-edits.csv) using [these eparams](https://github.com/timrdf/ieeevis/blob/master/data/source/hcil-cs-umd-edu/IEEE-VAST-Challenge-2008-mc2/version/paraiso-edits.csv.e1.params.ttl). The CSV, in turn, was transformed from [this text file](https://github.com/timrdf/ieeevis/blob/master/data/source/hcil-cs-umd-edu/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/manual/paraiso-edits.txt) using [this awk script](https://github.com/timrdf/ieeevis/blob/master/data/source/hcil-cs-umd-edu/IEEE-VAST-Challenge-2008-mc2/src/paraiso-edits.awk). See [prepare.sh](https://github.com/timrdf/ieeevis/blob/master/data/source/hcil-cs-umd-edu/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/prepare.sh) (and note that we [missed 10 b/c of unicode](https://github.com/timrdf/ieeevis/blob/master/data/source/hcil-cs-umd-edu/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/doc/unicode-issues.txt)).

The following query ([results](http://ieeevis.tw.rpi.edu/sparql?default-graph-uri=&query=prefix+rdfs%3A++%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0D%0Aprefix+prov%3A++%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fprov%23%3E%0D%0Aprefix+nfo%3A+++%3Chttp%3A%2F%2Fwww.semanticdesktop.org%2Fontologies%2F2007%2F03%2F22%2Fnfo%23%3E%0D%0Aprefix+vocab%3A+%3Chttp%3A%2F%2Fieeevis.tw.rpi.edu%2Fsource%2Fhcil-cs-umd-edu%2Fdataset%2FIEEE-VAST-Challenge-2008-mc2%2Fvocab%2F%3E%0D%0A%0D%0Aselect+distinct+%3Fcommit+%3Ftime+%3Fuser+%3Fminor+%3Fsize+%3Fcomment%0D%0Awhere+%7B%0D%0A++graph+%3Chttp%3A%2F%2Fieeevis.tw.rpi.edu%2Fsource%2Fhcil-cs-umd-edu%2Fdataset%2FIEEE-VAST-Challenge-2008-mc2%2Fversion%2F2008-Mar-15%3E+%7B+%0D%0A++++%3Fcommit+a+vocab%3ACommit+.%0D%0A++++optional+%7B+%3Fcommit+rdfs%3Acomment+++++++++++%3Fcomment+%7D%0D%0A++++optional+%7B+%3Fcommit+prov%3AendedAtTime+++++++%3Ftime++++%7D%0D%0A++++optional+%7B+%3Fcommit+prov%3AwasAssociatedWith+%3Fuser++++%7D%0D%0A++++optional+%7B+%3Fcommit+a+%3Fminor.+filter%28%3Fminor+%3D+vocab%3AMinor%29+%7D%0D%0A++++optional+%7B+%3Fcommit+prov%3Agenerated+%5B+nfo%3AbyteSize+%3Fsize+%5D+%7D%0D%0A++%7D%0D%0A%7D%0D%0Aorder+by+%3Ftime&format=text%2Fhtml&timeout=0&debug=on)) provides the equivalent content of what is in the [CSV](https://github.com/timrdf/ieeevis/blob/master/data/source/hcil-cs-umd-edu/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/manual/paraiso-edits.csv):

```
prefix rdfs:  <http://www.w3.org/2000/01/rdf-schema#>
prefix prov:  <http://www.w3.org/ns/prov#>
prefix nfo:   <http://www.semanticdesktop.org/ontologies/2007/03/22/nfo#>
prefix vocab: <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/vocab/>

select distinct ?commit ?time ?user ?minor ?size ?comment
where {
  graph <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15> { 
    ?commit a vocab:Commit .
    optional { ?commit rdfs:comment           ?comment }
    optional { ?commit prov:endedAtTime       ?time    }
    optional { ?commit prov:wasAssociatedWith ?user    }
    optional { ?commit a ?minor. filter(?minor = vocab:Minor) }
    optional { ?commit prov:generated [ nfo:byteSize ?size ] }
  }
}
order by ?time
```


## MC1 - Wiki Editors

Visualization types:
* [Edit counts](https://github.com/timrdf/ieeevis/wiki/IEEE-VAST-Challenge-2008#edit-count-long-tail)
* [Disagreement Graph](https://github.com/timrdf/ieeevis/wiki/IEEE-VAST-Challenge-2008#disagreement-graph)
* [Timelines](https://github.com/timrdf/ieeevis/wiki/IEEE-VAST-Challenge-2008#timelines)
* [Excluded data](https://github.com/timrdf/ieeevis/wiki/IEEE-VAST-Challenge-2008#exclusions)
* [Novel investigations](https://github.com/timrdf/ieeevis/wiki/IEEE-VAST-Challenge-2008#participants-novel-analyses)

Edit comment topics:
* [Community Norms and Procedures](https://github.com/timrdf/ieeevis/wiki/IEEE-VAST-Challenge-2008#community-norms-and-procedures)
* [Section edits](https://github.com/timrdf/ieeevis/wiki/IEEE-VAST-Challenge-2008#page-section-edits)
* [Miami Lectures](https://github.com/timrdf/ieeevis/wiki/IEEE-VAST-Challenge-2008#miami-lectures)
* [Violent terms](https://github.com/timrdf/ieeevis/wiki/IEEE-VAST-Challenge-2008#violent-terms)

Social network analysis results:
* Paraiso [Supporters](https://github.com/timrdf/ieeevis/wiki/IEEE-VAST-Challenge-2008#supporters) / [Opposers](https://github.com/timrdf/ieeevis/wiki/IEEE-VAST-Challenge-2008#opposers) ([Pro/Con Paraiso measures](https://github.com/timrdf/ieeevis/wiki/IEEE-VAST-Challenge-2008#procon-paraiso-measures))
* [Spammers](https://github.com/timrdf/ieeevis/wiki/IEEE-VAST-Challenge-2008#spammers)
* [Moderators and bots](https://github.com/timrdf/ieeevis/wiki/IEEE-VAST-Challenge-2008#moderators-and-bots)

### Editors

```
prefix vocab: <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/vocab/>

select distinct ?user
where {
  graph <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15> { 
    ?user a vocab:User
  }
}
order by ?user
```

#### Edit count long tail

[Beijing University](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Beijing%20University%20-%20GeoTemporalNet/) **did not** discuss the frequency distribution of editors' edits.

[CMU](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Carnegie%20Mellon/WikiEdits-1.pdf) 

    * "The second graph, Figure 2, shows the number of edits each editor made. The 
graph shows a few very active editors (large circles) and many editors which only made one or 
two edits (tiny dots). Additionally we can see from the colors that the majority of edits made by 
the active editors were good edits since these editors appear as green. Conversely infrequent 
editors are much more likely to have their edits removed; many of the small dots are colored 
bright orange indicating that 100% of their edits were removed. "

[INRIA](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/INRIA%20Bordeaux%20-%20VizWhiz/) **did not** discuss the frequency distribution of editors' edits.

[National University of Singapore](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/National%20University%20of%20Singapore%20-%20VASu/) **did not** discuss the frequency distribution of editors' edits.

[Palantir](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Palantir%20Technologies/) "username of the wiki users in a histogram on the right (ranked by number of edit performed)"

<img src="http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Palantir%20Technologies/index_files/image022.jpg"/>

[Penn State](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Pennsylvania%20State%20University%20-%20NEVAC/) points out that "Among 387 users, most users only made one edit." We can see the distribution with the following query.

```
PREFIX prov: <http://www.w3.org/ns/prov#>
prefix vocab: <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/vocab/>

select ?user (count(distinct(?commit)) as ?c)
where {
  graph <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15> { 
    ?commit prov:wasAssociatedWith ?user .
  }
}
group by ?user
order by desc(?c)
```

[University of Zagreb](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/VRVis%20Research%20Center%20-%20ComVis/) "Looking at the histogram of number of changes per user (Link), those most active, but not already identified as protestors nor critics, do not show any explicit signs of support or criticism of Paraiso."

<img src="http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/VRVis%20Research%20Center%20-%20ComVis/images/users.bmp"/>

### Disagreement Graph

Of the 12 submissions, 7 made a disagreement graph and 5 did not. One of the 5 that did not make a disagreement graph appears to depend heavily on recognizing reverting edits, while the remaining 4 did not indicate any automated ability to recognize reverting edits.

[Beijing University](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Beijing%20University%20-%20GeoTemporalNet/) created a social network graph where RED edges are "against" and BLUE edges are "support".

```
We focus on 2 kinds of sentence structures:
  the first kind is 'revert sb1 to sb2';
  the second kind is 'undo sb1'. 

By the first sentence structure, we can know that
  the contributor is against sb1 and supports sb2.
By the second sentence structure, we can know that
  the contributor is against sb1. 

There are some synonyms and abbreviations for the keywords 'revert' and 'undo'. 

The synonyms and abbreviations of the keyword 'revert'
  in the Wikipedia's Paraiso page are:
    'reverted', 'rv', 'rv.', 'rv/v' and 'rvv'. 

The synonyms and abbreviations of the keyword 'undo'
  in the Wikipedia's Paraiso page are: 
    'undid'.
```

[Beijing University](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Beijing%20University%20-%20GeoTemporalNet/) offers the following pro/con network among editors:

<img src="http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Beijing%20University%20-%20GeoTemporalNet/index.files/image001.png"/>

```
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX prov: <http://www.w3.org/ns/prov#>
prefix vocab: <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/vocab/>

select distinct ?time ?comment
where {
  graph <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15> { 
    ?commit a vocab:Commit; rdfs:comment ?comment .
    optional { ?commit prov:endedAtTime ?time }
    filter(regex(?comment,'revert')||
           regex(?comment,'rv ')   ||
           regex(?comment,'rv. ')  ||
           regex(?comment,'rv.v')  ||
           regex(?comment,'rvv')
    )
  }
}
```

[CMU](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Carnegie%20Mellon/WikiEdits-1.pdf) "We used hand coded heristics to identify edits that reverted a previous edit and visualized this data to find the social networks amungst the wiki editors."
    * "we chose to begin our exploration by looking at the relations between editors based on their 
removal of each other’s posts. We wrote several interpreters which used several heuristics to 
determine which editor had removed the post of what other editor producing a list of pairs of 
editors and removed editors. We also did an analysis of word frequency and identified common 
words used to indicate post reverts due to spelling, grammar and typos. "
    * " The first is graph of all the removers and 
removed editor pairs can be seen in Figure 1. The graph shows a set of highly connected editors 
in the center which are interconnected and responsible for removing quite a few other people's 
posts. It also shows a large number of editors around the border which are connected in groups 
of two or three. "

[INRIA](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/INRIA%20Bordeaux%20-%20VizWhiz/) skips over how the disagreement graph is generated: *"We began our investigation by parsing the wikipedia edit logs and importing the generated disagreement graph into GraphViz and Tulip."* The disagreement graph is *"The nodes in the graph correspond to the list of wikipedia editors while the edges correspond to the number of times the two editors disagreed over a point of view in the edit logs."* It is shown below.

<img src="http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/INRIA%20Bordeaux%20-%20VizWhiz/index_files/image002.gif"/>


[National University of Singapore](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/National%20University%20of%20Singapore%20-%20VASu/) generates their disagreement graph using:
* first we find the word frequency of edits
* Among the high frequency words we found words expressing the refutation
* *"Using the list of refutation words and editors name we wrote perl program to find the refutation link between editors if edit contains the refutation word and name of person against whom some action is taken by editor of the current edit."
* Doing these processing of data we filter out 1009 records to 89 unique records and out of total 387 editors we got down to focus on 90 editors.
* we use inference rule like if A refutes B and B refutes C then A&C is possibly in same group (group of friends).
* We can make red-black tree like graph of refutation links. Where we consider the red color nodes representing the group of people supporting Paraiso movement and green color nodes ( instead of black) representing group of people opposing Paraiso movement.

<img src="http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/National%20University%20of%20Singapore%20-%20VASu/images/WikiGroupVisualization.bmp"/>


[Oculus Info](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Oculus%20Info%20Inc/)
* "The second pattern was of subsequent offsetting changes in file size and are indicative of editing wars. These two patterns in the file showed differences of opinion; an editor either supported another editor’s claims or refuted them. The relationships between editors were recorded in a spreadsheet in two columns (Refutes, Supports) based on two scenarios:
    * If A opposes G, then A refutes G
    * If P restores E’s prior version, then P supports E."
* "In order to view factions between editors who supported and refuted each other"
* creates a disagreement graph and an agreement graph, shown below.
* "Although these two diagrams are useful for focusing on disagreement between individuals, another diagram outlines members and their factions."
* They also create a scalar measurement for pro/con; see [below](https://github.com/timrdf/ieeevis/wiki/IEEE-VAST-Challenge-2008#procon-pairso).

<img src="http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Oculus%20Info%20Inc/large_images/Figure2.jpg" alt="oculus disagreement graph"/>

<img src="http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Oculus%20Info%20Inc/large_images/Figure3.jpg" alt="oculus agreement graph"/>


[PNNL CORE](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Pacific%20Northwest%20National%20Laboratory%20-%20CORE/) **does not** make a disagreement graph.


[Palantir](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Palantir%20Technologies) 
* Palantir **did not** make a disagreement graph; instead they looked at alternating edits within a high-activity interval of time.
* "We then used the Browser view to examine the details of each post in order to identify potential factions. Although these were sometimes readily determinable based on the contents of the post, often the flame wars consisted of little more than an initial comment and multiple people posting `rv [revert] vandalism` in an attempt to restore their favored version of the text (Figure 5: A revert war from the original file of edits)."

<img src="http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Palantir%20Technologies/Final%20Pics/5-backforth.jpg"/>


[Penn State](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Pennsylvania%20State%20University%20-%20NEVAC/)
* "In the first step, we created a set of rules to extract the revert patterns in the summary field. We classified the revert patterns in to three types."
* "The first type is 'revert'. For these patterns, the authors of those edits undid others' work and returned the page to previous versions. For example, if the pattern `Reverted 1 edit by [author2]` appears, we can obtain a triple (author, revert, author2)."
* "The second type of patterns is 'undo'. The difference between undo and revert is that by doing undo, users can revert a single edit without simultaneously undoing all constructive changes that have been made since. An example of an 'undo' pattern is `Undid revision xxxxxxxxx by [author2]`. 
    * Both 'revert' and 'undo' patterns indicate that the authors edited the page disagreed the changes made by author2."
* "The third type of revert patterns is 'revertTo'. Unlike the other two types of patterns, a 'revertTo' edit might indicate that the authors edited the page think the changes made by author2 could be better than the current versions. Sometimes, a 'revertTo' pattern may appear with a 'revert' pattern. For example, in a summary contains the pattern `reverting possible vandalism by [author2] to last good revision by [author3]`, we could obtain two triples (author, revert, author2) and (author, revertTo, author3). By extracting the patterns, we can create a reverting graph by creating nodes as authors and linking nodes with the three types of patterns extracted from wiki history."


[NCSA](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/University%20of%20Illinois%20National%20Center%20for%20Superc/) **does not** make a disagreement graph, but depends heavily on knowing which edits are reversions.

[University of Washington](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/University%20of%20Washington%20-%20PARVAC%20Team/index.html) **does not** make a disagreement graph, and does not seem to have automated ability to recognize which edits are reversions. They used manually-coded colors, which may have indicated reversions but it is not reported.

[University of Zagreb](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/VRVis%20Research%20Center%20-%20ComVis/) **did not** make a disagreement graph.

[VSTI](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Vision%20Systems%20and%20Technology%20-%20Prajna%20Project/)
* "First, we created a social graph using those edits which reverted a previous edit. This usually signified either a vandalism reversion, or a contentious discussion."
* "This process created a number of disjoint networks which we could examine in detail. We added color coding to identify vandals (red), normal editors (blue), and contentious editors (purple). We defined a contentious editor as one who had some edits that were identified as vandalism by a member of an opposing faction, but those edits made up less than 50% of their total edits. The reversion types were identified as either a simple reversion, a Good Faith reversion (or correction), or an Undoing of a Reversion. Each of these reversion types could be included or excluded from the display."
* "by parsing common phrases, particularly for reversions, we were able to glean a reasonable amount of information. "
* "Two of the principal editors, [VictoriaV](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/VictoriaV) and [Rm99](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Rm99), had a large count of reversions to each other." can be shown with the following query.

<img src="http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Vision%20Systems%20and%20Technology%20-%20Prajna%20Project/Discussion.jpg"/>

```
prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#>
prefix prov: <http://www.w3.org/ns/prov#>
prefix vocab: <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/vocab/>
prefix user: <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/>

select ?time ?user ?comment
where {
  graph <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15> { 
    ?commit rdfs:comment ?comment; prov:wasAssociatedWith ?user; prov:endedAtTime ?time .
   filter(?user = user:VictoriaV || ?user = user:Rm99)
  }
}
order by ?time
```

#### Community Norms and Procedures

[PNNL CORE](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Pacific%20Northwest%20National%20Laboratory%20-%20CORE/) "leading to freezing of the page and violations of the three revert rule." But, "Freeze" was only mentioned in [one comment](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/commit/949):

```
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX prov: <http://www.w3.org/ns/prov#>
prefix vocab: <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/vocab/>

select ?commit ?time ?user ?comment
where {
  graph <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15> { 
    ?commit rdfs:comment ?comment; prov:wasAssociatedWith ?user; prov:endedAtTime ?time
    filter(regex(?comment,'freeze','i'))
  }
}
order by ?comment
```

### Timelines

[CMU](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Carnegie%20Mellon/WikiEdits-1.pdf) does not seem to do a timeline.

[Palantir](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Palantir%20Technologies/) *"The time centric team noticed periodic spikes of activity, probably representing controversial edits of a certain segment or 'lame wars' (figure 3)."* It's not clear how the magnitudes in the following timeline are determined. Is it total number of edits per day (since `cursor` is on `Fri22`)?

<img src="http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Palantir%20Technologies/Final%20Pics/3-timeline.jpg"/>

We can try to reproduce the "total number of edits per day" graph using the following query, which isn't working on ieeevis.tw, but is on [opendap.tw](http://opendap.tw.rpi.edu/sparql?default-graph-uri=&query=prefix+prov%3A++%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fprov%23%3E%0D%0Aprefix+vocab%3A+%3Chttp%3A%2F%2Fieeevis.tw.rpi.edu%2Fsource%2Fhcil-cs-umd-edu%2Fdataset%2FIEEE-VAST-Challenge-2008-mc2%2Fvocab%2F%3E%0D%0A%0D%0Aselect+%3Fyear+%3Fmonth+%3Fday+%28count%28distinct+%3Fcommit%29+as+%3Ftotal%29%0D%0Awhere+%7B%0D%0A++graph+%3Chttp%3A%2F%2Fieeevis.tw.rpi.edu%2Fsource%2Fhcil-cs-umd-edu%2Ffile%2FIEEE-VAST-Challenge-2008-mc2%2Fversion%2F2008-Mar-15%2Fconversion%2Fhcil-cs-umd-edu-IEEE-VAST-Challenge-2008-mc2-2008-Mar-15.ttl.gz%3E+%7B+%0D%0A++++%3Fcommit+prov%3AendedAtTime+%3Ftime%0D%0A++%7D%0D%0A%7D%0D%0Agroup+by+%28year%28%3Ftime%29+as+%3Fyear%29+++%28month%28%3Ftime%29+as+%3Fmonth%29+++%28day%28%3Ftime%29+as+%3Fday%29%0D%0Aorder+by+%3Fyear+%3Fmonth+%3Fday&format=text%2Fhtml&timeout=0&debug=on) in a [different graph name](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/file/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/conversion/hcil-cs-umd-edu-IEEE-VAST-Challenge-2008-mc2-2008-Mar-15.ttl.gz):

```
prefix prov:  <http://www.w3.org/ns/prov#>
prefix vocab: <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/vocab/>

select ?year ?month ?day (count(distinct ?commit) as ?total)
where {
  graph <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15> { 
    ?commit prov:endedAtTime ?time
  }
}
group by (year(?time) as ?year)   (month(?time) as ?month)   (day(?time) as ?day)
order by ?year ?month ?day
```

Palantir's and Penn States timelines autocorrelate well. Our reproduction does not seem to match Palantir's values exactly. Penn States' is too fuzzy to compare specific values.

[Penn State](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Pennsylvania%20State%20University%20-%20NEVAC/):
* "Time series view of the page size (the time series on the bottom) indicates the maximum, minimum, and average page size for everyday."
* "About every two weeks, there is a mass amount of edits"

<img src="http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Pennsylvania%20State%20University%20-%20NEVAC/index_files/image006.png"/>

[NCSA](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/University%20of%20Illinois%20National%20Center%20for%20Superc/)
* "Figure 1 shows a scatter plot with date shown across the x-axis with time shown across the y-axis. Overlaid on the scatter plot is a line graph showing the page size."

<img src="http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/University%20of%20Illinois%20National%20Center%20for%20Superc/index_files/image012.jpg"/>

The yellow squares in the scatter plot above can be reproduced with the following query (which works [against opendap.tw](http://opendap.tw.rpi.edu/sparql?default-graph-uri=&query=prefix+prov%3A++%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fprov%23%3E%0D%0Aprefix+vocab%3A+%3Chttp%3A%2F%2Fieeevis.tw.rpi.edu%2Fsource%2Fhcil-cs-umd-edu%2Fdataset%2FIEEE-VAST-Challenge-2008-mc2%2Fvocab%2F%3E%0D%0A%0D%0Aselect+%28year%28%3Ftime%29+as+%3FX_year%29+++%28month%28%3Ftime%29+as+%3FX_month%29+++%28day%28%3Ftime%29+as+%3FX_day%29+%28hours%28%3Ftime%29+as+%3FY_hour%29+%28minutes%28%3Ftime%29+as+%3FY_minute%29+%28seconds%28%3Ftime%29+as+%3FY_second%29%0D%0Awhere+%7B%0D%0A++graph+%3Chttp%3A%2F%2Fieeevis.tw.rpi.edu%2Fsource%2Fhcil-cs-umd-edu%2Ffile%2FIEEE-VAST-Challenge-2008-mc2%2Fversion%2F2008-Mar-15%2Fconversion%2Fhcil-cs-umd-edu-IEEE-VAST-Challenge-2008-mc2-2008-Mar-15.ttl.gz%3E+%7B+%0D%0A++++%3Fcommit+prov%3AendedAtTime+%3Ftime%0D%0A++%7D%0D%0A%7D%0D%0Aorder+by+%3FX_year+%3FX_month+%3FX_day+%3FY_hour+%3FY_minute+%3FY_second&format=text%2Fhtml&timeout=0&debug=on) in a [separate graph](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/file/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/conversion/hcil-cs-umd-edu-IEEE-VAST-Challenge-2008-mc2-2008-Mar-15.ttl.gz), and [against ieeevis.tw](http://ieeevis.tw.rpi.edu/sparql?default-graph-uri=&query=prefix+prov%3A++%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fprov%23%3E%0D%0Aprefix+vocab%3A+%3Chttp%3A%2F%2Fieeevis.tw.rpi.edu%2Fsource%2Fhcil-cs-umd-edu%2Fdataset%2FIEEE-VAST-Challenge-2008-mc2%2Fvocab%2F%3E%0D%0A%0D%0Aselect+%28year%28%3Ftime%29+as+%3FX_year%29+++%28month%28%3Ftime%29+as+%3FX_month%29+++%28day%28%3Ftime%29+as+%3FX_day%29+%28hours%28%3Ftime%29+as+%3FY_hour%29+%28minutes%28%3Ftime%29+as+%3FY_minute%29+%28seconds%28%3Ftime%29+as+%3FY_second%29%0D%0Awhere+%7B%0D%0A++graph+%3Chttp%3A%2F%2Fieeevis.tw.rpi.edu%2Fsource%2Fhcil-cs-umd-edu%2Fdataset%2FIEEE-VAST-Challenge-2008-mc2%2Fversion%2F2008-Mar-15%3E+%7B+%0D%0A++++%3Fcommit+prov%3AendedAtTime+%3Ftime%0D%0A++%7D%0D%0A%7D%0D%0Aorder+by+%3FX_year+%3FX_month+%3FX_day+%3FY_hour+%3FY_minute+%3FY_second&format=text%2Fhtml&timeout=0&debug=on)):

```
prefix prov:  <http://www.w3.org/ns/prov#>
prefix vocab: <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/vocab/>

select (year(?time) as ?X_year)   (month(?time) as ?X_month)   (day(?time) as ?X_day) (hours(?time) as ?Y_hour) (minutes(?time) as ?Y_minute) (seconds(?time) as ?Y_second)
where {
  graph <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15> { 
    ?commit prov:endedAtTime ?time
  }
}
order by ?X_year ?X_month ?X_day ?Y_hour ?Y_minute ?Y_second
```


[University of Washington](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/University%20of%20Washington%20-%20PARVAC%20Team/) looked at page size over time:

<img src="http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/University%20of%20Washington%20-%20PARVAC%20Team/media/1%20figure%207.jpg"/>

[University of Zagreb](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/VRVis%20Research%20Center%20-%20ComVis/) "page size change through time. We could see there were periods of drastic reduction in page size, followed by return to the state before the change."

<img src="http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/VRVis%20Research%20Center%20-%20ComVis/images/size_change.bmp"/>

### Participants' Novel Analyses

[Beijing University](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Beijing%20University%20-%20GeoTemporalNet/) looked at ratio of support and opposition reverts.

[VSTI](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Vision%20Systems%20and%20Technology%20-%20Prajna%20Project/) breaks networks down by the wiki page sections that editors were involved with.

#### Acceptance of edits

[CMU](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Carnegie%20Mellon/WikiEdits-1.pdf) looked at the percentage of posts which were removed by another user.

[Oculus](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Oculus%20Info%20Inc/)
* "their views ... are viewed as unreasonable by the wikipedia community"
* "although they speak against Paraiso their criticism seems to be accepted"

[PNNL](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Pacific%20Northwest%20National%20Laboratory%20-%20CORE/)
* "all edits by users that have IP addresses were removed later as vandalism"
* "there are other contributors whose edits were accepted"
* "VictoriaV doesn't make changes after Savanna or Amado or RyogaNica, and reverts edits back to their versions".

#### Classifying bots, moderators, and spammers

[INRIA](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/INRIA%20Bordeaux%20-%20VizWhiz/) provides a toplogical pattern to find bots and moderators, and distinguish between spammers-general and drastic spammers.

[VRVis](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/VRVis%20Research%20Center%20-%20ComVis/) discuss a group of "most active but not already identified as protestors nor critics" that "not only make the most changes, but also add a lot of content and sources, which makes it look like they're very familiar with the subject matter". Who are these people?

#### Polarity displacement

[Oculus](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Oculus%20Info%20Inc/)
* used an ill-defined pro/con metric and displaced users into 2 dimensions over time. They provide an almost-concrete example.
* claims "Users who delete the record seem to only do so once and are corrected by BackBot only once'

[U of Washington](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/University%20of%20Washington%20-%20PARVAC%20Team/links/wiki-1.html) manually coded 3 dimensions: political stance, objectivity, and self-presentation.

#### Users hiding behind IPs / fake bots

[Penn State](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Pennsylvania%20State%20University%20-%20NEVAC/) "based on the conversation in the Civility section of the discussion page, we suspect that Rm99 sometimes entered the wiki page with [IP address 81.96.243.x](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/81_96_243_x)." (verify that nothing was lost in translation by [checking the source file](https://github.com/timrdf/ieeevis/blob/master/data/source/hcil-cs-umd-edu/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/manual/paraiso-edits.txt))

[NCSA](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/University%20of%20Illinois%20National%20Center%20for%20Superc/) speculate that a BakBOT edit is fake b/c it is missing a reference number.

* [# (cur) (last) 03:30, 19 September 2006 BakBOT (Talk | contribs) (97,765 bytes) (Reverting possible vandalism by Special:Contributions/Alphanzo (see here). If this is a mistake, report it. Thanks, BakBOT. (Bot))](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/commit/497)
* [# (cur) (last) 03:16, 19 September 2006 Alphanzo (Talk | contribs) m (moved Paraiso to GUNNED DOWN SIX DOCTORS AND NURSES IN COLD BLOOD)](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/commit/498)
* [# (CUR) (LAST) 03:09, 19 SEPTEMBER 2006 EDEMIR (TALK | CONTRIBS) (97,530 BYTES) (?HOME HEALTH CARE - ADDED CONFRONTATION OF PARAISO MEMBERS AND DEPT OF HEALTH)](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/commit/500)
 
Short Answer:
The above evidence indicates that [Alphanzo](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Alphanzo) edited the web page to report confrontation between Paraiso members and the Department of Health and the user "moved" "Paraiso to GUNNED DOWN SIX DOCTORS AND NURSES IN COLD BLOOD". We must point out that this wiki edit does not conform to the standard wiki edit line. As it is missing the byte size of the wiki page and replaced with an "m" highlighted in yellow above. BakBOT, a user (perhaps automated) who regularly reverts "vandalism" page edits, shortly removed [Alphanzo](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Alphanzo) edits. However, comparing this [BakBOT](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/BakBOT) edit with other [BakBOT](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/BakBOT) edits a reference number is missing. For example, the [BakBOT](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/BakBOT) edit below shows the reference number highlighted in yellow. We speculate that this is a fake [BakBOT](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/BakBOT) edit.

[# (cur) (last) 19:20, 8 October 2006 BakBOT (Talk | contribs) (99,477 bytes) (Reverting possible vandalism by Special:Contributions/128.125.81.x. If this is a mistake, report it. Thanks, BakBOT. (8279) (Bot))](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/commit/412)


```
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
select distinct ?s where {?s rdfs:comment ?desc filter(regex(?desc,'.*GUNNED DOWN SIX.*'))} LIMIT 100
```

```
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
select distinct * where {?s a <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/vocab/Minor>; rdfs:comment ?comment} order by ?comment
```

```
PREFIX dcterms: <http://purl.org/dc/terms/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX prov: <http://www.w3.org/ns/prov#>
prefix user: <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/>

select distinct *
where {
  ?s prov:wasAssociatedWith user:BakBOT;
  rdfs:comment ?comment
}
order by ?comment
```

#### Sentiment rating of all words

[NEVAC](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Pennsylvania%20State%20University%20-%20NEVAC/) assign a -1 to 1 rating for all words used.

#### Temporal patterns

[NCSA](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/University%20of%20Illinois%20National%20Center%20for%20Superc/) claim a 2 week pattern for flood of edits, though it doesn't seem obvious in the view they show.

### Page Section Edits

Edit comments containing a pattern "^\?SECTION-TITLE ?-?" e.g. `?Free Zone links -` indicate that a particular section was edited. What other sections were edited? Comments beginning with e.g. `?Replaced page with 'CULT!'` seem to be an exception to this "edited section" rule.

```
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX prov: <http://www.w3.org/ns/prov#>
prefix vocab: <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/vocab/>

select ?time ?user ?comment
where {
  graph <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15> { 
    ?commit rdfs:comment ?comment; prov:wasAssociatedWith ?user; prov:endedAtTime ?time
    filter(regex(?comment,'^\\?'))
  }
}
order by ?comment
```

#### Section: Civility

[INRIA](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/INRIA%20Bordeaux%20-%20VizWhiz/)

[Penn State](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Pennsylvania%20State%20University%20-%20NEVAC/): "In addition, based on the conversation in the Civility section of the discussion page, we suspect that [Rm99](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Rm99) sometimes entered the wiki page with IP address 81.96.243.x."

#### Section: Controversy and criticism

[Oculus Info](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Oculus%20Info%20Inc/): "After filtering the record for editing wars the term “controversy and criticism” kept reappearing along with country names and obscenities."

[VSTI](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Vision%20Systems%20and%20Technology%20-%20Prajna%20Project/)
* "Certain topics, such as Controversy and Criticism, provided insight into various Paraiso activities."
* points out that edits can center around a particular topic, e.g. "?Controversy and criticism" in [his video @0:55](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Vision%20Systems%20and%20Technology%20-%20Prajna%20Project/Wiki.htm)

```
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX prov: <http://www.w3.org/ns/prov#>
prefix vocab: <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/vocab/>

select ?time ?user ?comment
where {
  graph <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15> { 
    ?commit rdfs:comment ?comment; prov:wasAssociatedWith ?user; prov:endedAtTime ?time
    filter(regex(?comment,'^\\?Controversy and criticism'))
  }
}
order by ?time
```

#### Section: Home Health Care

[Penn State](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Pennsylvania%20State%20University%20-%20NEVAC/)
* "Who discusses health care issues: [Edemir](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Edemir); [RyogaNica](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/RyogaNica); [Sara](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Sara);"

[NCSA](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/University%20of%20Illinois%20National%20Center%20for%20Superc/)
* "We used the same tool to find keywords such as "health-care" to plot the locations and produce a list of editors."

The only six times "health" is mentioned is as the name of the section:

```
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX prov: <http://www.w3.org/ns/prov#>
prefix vocab: <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/vocab/>

select ?commit ?time ?user ?comment
where {
  graph <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15> { 
    ?commit rdfs:comment ?comment; prov:wasAssociatedWith ?user; prov:endedAtTime ?time
    filter(regex(?comment,'health','i'))
  }
}
order by ?comment
```

#### Section: Home schooling for girls

[Penn State](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Pennsylvania%20State%20University%20-%20NEVAC/): "Who discusses education issues: 71.68.15.x; [Alonso](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Alonzo); [Cortez](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Cortez); [Edemir](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Edemir); [RyogaNica](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/RyogaNica); [Sara](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Sara);"

But, "education" is only mentioned in two comments, as an image name (so how can they be discussing it? Answer: by mentioning '[school](http://ieeevis.tw.rpi.edu/sparql?default-graph-uri=&query=PREFIX+rdfs%3A+%3Chttp%3A%2F%2Fwww.w3.org%2F2000%2F01%2Frdf-schema%23%3E%0D%0APREFIX+prov%3A+%3Chttp%3A%2F%2Fwww.w3.org%2Fns%2Fprov%23%3E%0D%0Aprefix+vocab%3A+%3Chttp%3A%2F%2Fieeevis.tw.rpi.edu%2Fsource%2Fhcil-cs-umd-edu%2Fdataset%2FIEEE-VAST-Challenge-2008-mc2%2Fvocab%2F%3E%0D%0A%0D%0Aselect+%3Fcommit+%3Ftime+%3Fuser+%3Fcomment%0D%0Awhere+%7B%0D%0A++graph+%3Chttp%3A%2F%2Fieeevis.tw.rpi.edu%2Fsource%2Fhcil-cs-umd-edu%2Fdataset%2FIEEE-VAST-Challenge-2008-mc2%2Fversion%2F2008-Mar-15%3E+%7B+%0D%0A++++%3Fcommit+rdfs%3Acomment+%3Fcomment%3B+prov%3AwasAssociatedWith+%3Fuser%3B+prov%3AendedAtTime+%3Ftime%0D%0A++++filter%28regex%28%3Fcomment%2C%27school%27%2C%27i%27%29%29%0D%0A++%7D%0D%0A%7D%0D%0Aorder+by+%3Fcomment&format=text%2Fhtml&timeout=0&debug=on)' NOTE: having a topic model for the keyword search would have helped here):

```
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX prov: <http://www.w3.org/ns/prov#>
prefix vocab: <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/vocab/>

select ?commit ?time ?user ?comment
where {
  graph <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15> { 
    ?commit rdfs:comment ?comment; prov:wasAssociatedWith ?user; prov:endedAtTime ?time
    filter(regex(?comment,'education','i'))
  }
}
order by ?comment
```

[University of Zagreb](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/VRVis%20Research%20Center%20-%20ComVis/) "Heavily edited topics are mostly regarding home-schooling for girls, and recognizing Paraiso as a religion."

#### Section: Paraiso and other religions and Section: Paraiso as a state-recognized religion

[University of Zagreb](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/VRVis%20Research%20Center%20-%20ComVis/) "Heavily edited topics are mostly regarding home-schooling for girls, and recognizing Paraiso as a religion."

### General Topics

[VSTI](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Vision%20Systems%20and%20Technology%20-%20Prajna%20Project/) "To correctly identify topics, we matched the various topic names to each other using a word-distance algorithm. This removed simple typing errors or differences in capitalization."

### Maimi Lectures

[University of Washington](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/University%20of%20Washington%20-%20PARVAC%20Team/links/wiki-2.html) point out Miami Lectures.

[VRVis](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/VRVis%20Research%20Center%20-%20ComVis/) point out Miami Lectures




### Violent Terms

[Oculus Info](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Oculus%20Info%20Inc/): "A parser was used to do a key word search on violent terms creating a column called Potential Violence. If a key word appeared in the description field , then the associated Potential Violence Column was marked TRUE ."

[PNNL CORE](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Pacific%20Northwest%20National%20Laboratory%20-%20CORE/): "The content of the article, the discussion page, and the edits are all non-violent. There are no threats, no single person or people are consistently doing vandalism, and the most heated debates have only been about references and point of view. There are clearly some factions of people, and some of them are more vocal than others, but none have said anything about violence."

[Palantir](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Palantir%20Technologies/):
* "We discovered one allegation that the movement had killed several health professionals, but most of the comments held little more than name-calling."
* "The evidence suggesting that the Paraiso movement is tied to violence is neither very reliable nor conclusive, but there are grounds for suspicion. The first hint is founder Ferdinando Catalano's list of intellectual influences: Trotsky, Guevara, Jose Marti, and Pancho Villa. All of these individuals advocated the use of force to secure their own viewpoints, and it is hard to believe Catalano has overlooked this lesson. Moreover, several Wikipedia edits (which were quickly censored) imply criminal activities ('Belgium prosecuting') or outright violence ('GUNNED DOWN'). Finally, the Wikipedia discussion page suggests harsh treatment of dissent as well ('Getting angry over criticism of a leader...'; 'This is a group bent on... creating a theocracy in the US....'; '[Women] get... locked away if they refuse the males'...'). Since anyone can edit Wikipedia and the rest of our evidence is circumstantial, however, we can only conclude that the group may be violent."

[Penn State](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Pennsylvania%20State%20University%20-%20NEVAC/):
* `# (cur) (last) 03:16, 19 September 2006 Alphanzo (Talk | contribs) m (moved Paraiso to GUNNED DOWN SIX DOCTORS AND NURSES IN COLD BLOOD)`
* "In order to identify violent activities, we extract the words used by users in the wiki edit history. Our hypothesis is that violent activities could be recognized with some cue words. By remove stop words and applying stemming algorithm, we obtained 1279 unique words. We further applied natural language processing tools on the comments in the wiki edit history and assigned part of speech tags for the 1279 words. By inspecting those 1279 words, we manually assign a real value between -1.0 and 1.0 to selected words (the default value for every word is 0.0). A negative value indicates that a word has higher possibility to be used to describe violent activities (such as hate and attack). A positive value indicates that a word has higher possibility to be used to describe non-violent activities (such as good and agree). By selecting users and words of interest from the table view of authors and words, the graph view becomes an author-word graph which provides an intuitive way to visualize who use what words in the wiki edit history (Figure 4). By analyzing the author-word graph and the summary of wiki edit history with the steps to identify groups of people, we found the edit which may link the Paraiso movement to violent activities."
* "Figure 4. Author-word graph for visualization of who use what words in the wiki edit history."

[University of Washington](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/University%20of%20Washington%20-%20PARVAC%20Team/): "This Wiki edit data does not provide any evidence of violent activities by Paraiso supporters. To reach this conclusion, we ran keyword searches in the Wiki edits, looking for hints of violent activities. Keywords:
"violent/violence kill death beat protest attack"

[University of Zagreb](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/VRVis%20Research%20Center%20-%20ComVis/)  "those talking about ethics show that there was some suspicion about questionable acitvities and a possible crime."
* [# (cur) (last) 03:16, 19 September 2006 Alphanzo (Talk | contribs) m (moved Paraiso to GUNNED DOWN SIX DOCTORS AND NURSES IN COLD BLOOD)](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/commit/498)
* [# (cur) (last) 11:58, 18 November 2006 Amado (Talk | contribs) (114,196 bytes) (Deleted false statement. A person can only be declared afther it has been proven in a Justicia Juicio that he commited a high crime. Intro to C. Ethics 1998 is no longer used refer to 2006 edition only)](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/commit/207)
* [# (cur) (last) 11:38, 18 November 2006 Amado (Talk | contribs) (114,411 bytes) (?Ethics in Paraiso - Created subsection for Criticisms of Paraiso Ethics)](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/commit/209)

[VSTI](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Vision%20Systems%20and%20Technology%20-%20Prajna%20Project/) "In addition, [Edemir](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Edemir), a generally neutral editor, referred to a confrontation between Paraiso and the Dept. of Health. Shortly afterward, [Alphanzo](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Alphanzo) vandalized the page with assertions about violent activity. While this was vandalism, the temporal coincidence is suspect."

### Pro/Con Paraiso Measures

[Oculus Info](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Oculus%20Info%20Inc/) "measure net claims on the X axis (net claims = net unchallenged edits (supports) – net challenged edits (refutes)) and sentiment towards the Paraiso movement (+Y = For Paraiso, -Y = Against Paraiso, Y=0 Neutral/Indifferent) on the Y axis. All editors start at point (0,0) on the GT Config Spaces graph and drift in the 3D editor sentiment space based on their editing comments."

[Oculus Fig 5a](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Oculus%20Info%20Inc/large_images/Figure5a.jpg) shows how an edit by [VictoriaV](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/VictoriaV) ~22:56:48 challenges [Rm99](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Rm99)'s edit, pushing her positively in x and y, and his negatively in x and y. Let's look at that edit to see how they figured that out.

[PNNL CORE](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Pacific%20Northwest%20National%20Laboratory%20-%20CORE/) 
* "By skimming the edits, I was able to tell whether they were objective editors who didn't make many substantive changes but made grammar corrections, contributors who did a lot of work to the content, or just short-term single-edit users who were often vandals."
* "I originally had [RyogaNica](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/RyogaNica) and [Edemir](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Edemir) as a third faction, but in looking over their relationship with each other and the other factions, changed my mind."

[University of Washington](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/University%20of%20Washington%20-%20PARVAC%20Team/) did a manual coding of the editors based on:
* Political Stance
    * FOR / AGAINST movement (“for” is +2)
    * Indicates: How players feel about the Paraiso movement
    * Useful: Sets up the most basic dichotomy
* Objectivity
    * OBJECTIVE / BIASED presentation of self (“objective” is +2)
    * Indicates: How players handle the Wikipedia page and the importance of upholding the Wikipedia standards
    * Useful: Shows how important the quality/reliability of the article and a general scientific attitude (e.g., promoting referencing) are to the players
* Self-Presentation
    * EASYGOING / BELLIGERENT in how he/she discusses/edits (“easygoing” is +2)
    * Indicates: How people conduct themselves in discussion and in making edits
    * Useful: Can be used to uncover hidden agendas and expose fake neutrality, as well as simply to indicate vandals

These three dimensions led to a dendrogram:

<img src="http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/University%20of%20Washington%20-%20PARVAC%20Team/media/1%20figure%206.jpg"/>

[University of Zagreb](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/VRVis%20Research%20Center%20-%20ComVis/) "Following more active users, it was noticed that some of them make edits which are often identified as "POV pushing". They have a negative opinion of Paraiso, but express it more subtly. Their changes aren't big, but reading comments following them, it is apparent they are constantly expressing their opinion."

[University of Zagreb](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/VRVis%20Research%20Center%20-%20ComVis/) "Reading their edits, it was noticed that they not only make the most changes, but also add a lot of content and sources, which makes it look like they're very familiar with the subject matter, especially when invoking Catalano's speeches and Manifesto's content ("F did mention his influences in plenty of times, specialy during the Miami lectures", "Home schooling for girls - details added, there is clear rationale stated in the Manifesto")."

#### Supporters

[Beijing University](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Beijing%20University%20-%20GeoTemporalNet/) didn't identify Paraiso supporters in their top-level table, but...
* "we can find VictoriaV strongly support the Paraiso movement by reading the discussing page and wiki edits page."
* "We can find that the most controversial contributor may be VictoriaV, as there are a lot strong against edges link to him. His main opponents are Edemir, Rm99, Agustin, DailosTamanca, Sara et al."
* "We can also get that BakBOT, Edemir, Seina are friends.'
* "DailosTamanca, Genoveva and Mercenario97 are friends, while 82.152.249.x is an opponent to all of them."

[CMU](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Carnegie%20Mellon/WikiEdits-1.pdf) 
* "Pro-Paraiso: VictoriaV; RyogaNica; Savanna; 66.66.125.x;"

[INRIA](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/INRIA%20Bordeaux%20-%20VizWhiz/): 
* "Ardent Supporters for Paraiso movement: [VictoriaV](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/VictoriaV) and [RyogaNica](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/RyogaNica)"
* "We determined that VictoriaV and RyogaNica are supporters of the movement who post frequently"

[Oculus Info](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Oculus%20Info%20Inc/):
* [VictoriaV](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/VictoriaV) and [Savanna](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Savanna)  ([video @0:25](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Oculus%20Info%20Inc/wiki_video/c1.htm))
* [VictoriaV](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/VictoriaV) and [Savanna](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Savanna) refute a lot of the same people. ([Fig 2](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Oculus%20Info%20Inc/large_images/Figure2.jpg))
* "Notice [Savanna](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Savanna) and [VictoriaV](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/VictoriaV) share a strong agreement." (Fig 3 caption)
* "[VictoriaV](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/VictoriaV) is evaluated as being Pro Paraiso"

[PNNL CORE](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Pacific%20Northwest%20National%20Laboratory%20-%20CORE/): 
* "Faction A: [VictoriaV](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/VictoriaV) doesn't make changes after [Savanna](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Savanna) or [Amado](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Amado) or [RyogaNica](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/RyogaNica), and reverts edits back to their versions. So I would put those four together."

[Palantir](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Palantir%20Technologies/): 
* "Clearly partisan in favor of the Paraisos: [Amado](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Amado), [VictoriaV](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/VictoriaV), [RyogaNica](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/RyogaNica), [Socorro](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Socorro)"

[Penn State](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Pennsylvania%20State%20University%20-%20NEVAC/)
* "Supporters: [VictoriaV](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/VictoriaV), [RyogaNica](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/RyogaNica), [Amado](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Amado)"
* "If we find two users revert/undo each other several times (the width of edges indicate number of revision occurred), we put them into different groups. On the other hand, if we see revertTo link between two users, we tag them as the same group. By doing this, we found two more users in the supporters group, [RyogaNica](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/RyogaNica) and Amado. Based on the reverting graph, we found that [RyogaNica](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/RyogaNica) made several revisions on Rm99's, DailosTamanca's, and Edmir's edits (they are identified as challengers).  Amado made lots of edits and VictoriaV made a revertTo revision to Amado's edit. By reading Amado's comments on the table view of wiki edit (Figure 2). We suspect that Amado is a supporter of the Paraiso movement and tried to maintain the wiki page."

[NCSA](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/University%20of%20Illinois%20National%20Center%20for%20Superc/)
* "Paraiso supporters: [Amado](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Amado); [Sara](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Sara); [Edemir](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Edemir); [Agustin](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Agustin); [RyogaNica](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/RyogaNica); [Adriano](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Adriano); [Rm99](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Rm99); [DailosTamanca](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/DailosTamanca); [Socorro](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Socorro); [Ricarda](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Ricarda);"

[University of Washington](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/University%20of%20Washington%20-%20PARVAC%20Team/)
* "Strong supporters with scientific attitude (support movement; want wiki page to be credible)
e.g., [VictoriaV](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/VictoriaV), [Amado](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Amado), 66.66.125.x"
* "Devotees (support movement; don’t care about credibility of wiki page) e.g., [RyogaNica](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/RyogaNica)"

[University of Zagreb](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/VRVis%20Research%20Center%20-%20ComVis/)
* "Paraiso apologists: [RyogaNica](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/RyogaNica); VictoriaV; Amado; [Sara](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Sara); [Agustin](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Agustin)"

[VSTI](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Vision%20Systems%20and%20Technology%20-%20Prajna%20Project/)
* "Paraiso Supporters: Amado, Estirabot, Savanna, Socorro, VictoriaV"

#### Opposers

[Beijing University](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Beijing%20University%20-%20GeoTemporalNet/): 
* "The opponents of the VictoriaV etc.: [Edemir](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Edemir); [Rm99](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Rm99); [Augustin](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Augustin); [DailosTamanca](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/DailosTamanca); [Sara](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Sara); [Cuarto](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Cuarto)"

[CMU](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Carnegie%20Mellon/WikiEdits-1.pdf) 
* "Anti-Paraiso: Rm99; Dove; Sqeakbox"

[INRIA](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/INRIA%20Bordeaux%20-%20VizWhiz/):
* "Ardent Opposers of Paraiso movement: [Rm99](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Rm99) and [Augustin](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Augustin)"

[Oculus Info](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Oculus%20Info%20Inc/):
* [Rm99](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Rm99) ([video @0:30](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Oculus%20Info%20Inc/wiki_video/c1.htm))
* "[DailosTamanca](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/DailosTamanca), [Agustin](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Agustin) and [Rm99](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Rm99) all disagree with [VictoriaV](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/VictoriaV) quite often." (Fig 2 caption)
* "[Rm99](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Rm99) and [DailosTamanca](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/DailosTamanca) agree as well, but not as often this suggests a slight difference in opinion." (Fig 3 caption)
* "[Rm99](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Rm99) is adamantly Con Paraiso."

[PNNL CORE](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Pacific%20Northwest%20National%20Laboratory%20-%20CORE/): 
* "[Rm99](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Rm99) ; [DailosTamanca](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/DailosTamanca); [Sara](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Sara); [Agustin](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Agustin); [David Moron](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/David_Moron); [Edemir](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Edemir)"

[Palantir](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Palantir%20Technologies/): 
* "Clearly partisan against the Paraisos: [Agustin](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Agustin), [Rm99](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Rm99), [DailosTamanca](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/DailosTamanca), [David Moron](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/David_Moron), [Hinzel](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Hinzel)"

[Penn State](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Pennsylvania%20State%20University%20-%20NEVAC/)
* "Challengers: [Edemir](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Edemir), [Rm99](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Rm99), [DailosTamanca](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/DailosTamanca)"

[NCSA](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/University%20of%20Illinois%20National%20Center%20for%20Superc/)
* "Paraiso Critic: [VictoriaV](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/VictoriaV); 66.66.125.x; [Savanna](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Savanna);"

[University of Washington](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/University%20of%20Washington%20-%20PARVAC%20Team/)
* "Strong opposers with scientific attitude (oppose movement; want wiki page to be credible)
e.g., [Rm99](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Rm99), [Agustin](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Agustin)"
* "Denouncers (oppose movement; vandalize/maliciously attack/destroy wiki page; don’t want page/discussion to stabilize or become credible): e.g., Alejo, DavidMorÛn, other people/IPs that vandalize"

[University of Zagreb](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/VRVis%20Research%20Center%20-%20ComVis/)
* "Paraiso protestors: Absalon; Alejandrosanchez; Alejo; Honoratas; Molotover; Rosamaria
* "Paraiso critics: DailosTamanca; Rm99"

[VSTI](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Vision%20Systems%20and%20Technology%20-%20Prajna%20Project/)
* "Paraiso Supporters: Amado, Estirabot, Savanna, Socorro, VictoriaV"
* "Paraiso Opponents: 66.66.125.x, [Agustin](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Agustin), DailosTamanca, DavidMoron, Ricarda, Rm99"

### Spammers

#### General Spammers

[INRIA](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/INRIA%20Bordeaux%20-%20VizWhiz/): *"two types of spammers-general spammers like [Sevilla](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Sevilla) and drastic spammers like [Molotover](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Molotover) (refer to the wiki edits for bots vs moderators above). The former spam the page with minor edits, POV, page defacing which are rectified by the moderators. The latter are responsible for more drastic changes to the webpage  like page replacement  and are generally tackled by bots."*

[PNNL CORE](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Pacific%20Northwest%20National%20Laboratory%20-%20CORE/)
* "all edits by users that have IP addresses were removed later as vandalism, so I added filters to hide anything where the user was *.x or where the edit contained *.x"
* "There are other contributors whose edits were accepted, but their presence was so short, and the data available about the content of their edits so limited, that ultimately they could not be associated with any faction."

#### Drastic Spammers

[INRIA](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/INRIA%20Bordeaux%20-%20VizWhiz/): *"two types of spammers-general spammers like [Sevilla](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Sevilla) and drastic spammers like [Molotover](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Molotover) (refer to the wiki edits for bots vs moderators above). The former spam the page with minor edits, POV, page defacing which are rectified by the moderators. The latter are responsible for more drastic changes to the webpage  like page replacement  and are generally tackled by bots."*

[Penn State](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/University%20of%20Illinois%20National%20Center%20for%20Superc/) and others point out the edit comment [# (cur) (last) 03:16, 19 September 2006 Alphanzo (Talk | contribs) m (moved Paraiso to GUNNED DOWN SIX DOCTORS AND NURSES IN COLD BLOOD)](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/commit/498), which seems to indicate that the page was moved. When else was it moved? The query below shows three.

```
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX prov: <http://www.w3.org/ns/prov#>
prefix vocab: <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/vocab/>

select ?time ?user ?comment
where {
  graph <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15> { 
    ?commit rdfs:comment ?comment; prov:wasAssociatedWith ?user; prov:endedAtTime ?time
    filter(regex(?comment,'^moved Paraiso'))
  }
}
order by ?comment
```
### Moderators and Bots

[INRIA](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/INRIA%20Bordeaux%20-%20VizWhiz/) FILTERED "[only] considered editors with valid usernames rather than just IP addresses" and FILTERED "bots and moderators from the data. Bots and moderators mostly formed a cluster centered around themselves". They classify [Edemir](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Edemir) as a moderator and [BakBOT](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/BakBOT) as a bot that was against more drastic spammers (like page replacement).
* "Typical edits from [Edemir](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/Edemir) (a moderator) were like..."

### Exclusions

[INRIA](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/INRIA%20Bordeaux%20-%20VizWhiz/)
* "We considered editors with valid usernames rather than just IP addresses as most of the IP addresses recorded just 1 edit, thereby we believe that such anonymous edits were mostly aimed at spam."
* "First we filtered out bots and moderators from the data. Bots and moderators mostly formed a cluster centered around themselves"

[PNNL CORE](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Pacific%20Northwest%20National%20Laboratory%20-%20CORE/) 
* "a lot of records were (xxx,xxx bytes) with no other useful content, so I added a filter to hide them."
* "I noticed that all edits by users that have IP addresses were removed later as vandalism, so I added filters to hide anything where the user was *.x or where the edit contained *.x."

[Palantir](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Palantir%20Technologies/)
* "We decided to zoom in on these segments of the discussion and disregard the more quiet segments"
* "The majority of talk page entries were tied to minor players in the discussion and were discarded."

[Penn State](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Pennsylvania%20State%20University%20-%20NEVAC/): "for analyzing the reverting graph, we only select users who made more than 3 edits. "

[VSTI](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Vision%20Systems%20and%20Technology%20-%20Prajna%20Project/) "We also added the capability to filter out the editors based upon a minimum number of edits. This allowed us to ignore those editors who contributed little to the actual discussion. It also filtered out the vandals, who typically only vandalized the wiki page once or twice. Using this feature, we could see the major contributors to the article."

### Edit minority

[edits.rq.sparql.insight-1.graffle](https://github.com/timrdf/ieeevis/blob/master/data/source/ieeevis-tw-rpi-edu/IEEE-VAST-Challenge-2008-mc2-reverts/version/2014-Jun-20/manual/edits.rq.sparql.insight-1.graffle) shows that a user either ALWAYS marks their edits as minor, or NEVER. No user has ever marked one of her edits as minor, and another as not minor.

### Comment Categories

[20 Jun 2014 edits.rq.sparql.graffle](https://github.com/timrdf/ieeevis/blob/e553a98ac837aa623505c6ebe9f27dc875f84a52/data/source/ieeevis-tw-rpi-edu/IEEE-VAST-Challenge-2008-mc2-reverts/version/2014-Jun-20/manual/edits.rq.sparql.graffle) categorizes comments by Wiki page section and reversion.

[reverts.graffle.ttl.tdb.ttl](https://github.com/timrdf/ieeevis/blob/master/data/source/ieeevis-tw-rpi-edu/IEEE-VAST-Challenge-2008-mc2-reverts/version/2014-Jun-20/manual/reverts.graffle.ttl.tdb.ttl) types them to [revert:Revert](http://ieeevis.tw.rpi.edu/source/ieeevis-tw-rpi-edu/dataset/IEEE-VAST-Challenge-2008-mc2-reverts/vocab/Revert).

The following query will list the manually-classified reverts:

```
prefix reverts: <http://ieeevis.tw.rpi.edu/source/ieeevis-tw-rpi-edu/dataset/IEEE-VAST-Challenge-2008-mc2-reverts/vocab/>

select distinct ?commit
where {
  graph <http://ieeevis.tw.rpi.edu/source/ieeevis-tw-rpi-edu/dataset/IEEE-VAST-Challenge-2008-mc2-reverts/version/2014-Jun-20> { 
    ?commit a reverts:Revert
  }
}
```

Mock up of how we'll model each of the 4 kinds of reversions, which against and/or support a user.

```
@prefix user: <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/>.
@prefix reverts: <http://ieeevis.tw.rpi.edu/source/ieeevis-tw-rpi-edu/dataset/IEEE-VAST-Challenge-2008-mc2-reverts/vocab/>.
@prefix social: <http://ieeevis.tw.rpi.edu/source/ieeevis-tw-rpi-edu/dataset/IEEE-VAST-Challenge-2008-mc2-reverts-social/vocab/>.

# Reverts that don't mention being against nor for an editor
<http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/commit/423>
    rdfs:comment "revert vandalism";
    a reverts:Revert;
    # against the user that made the previous edit:
    # prov:wasInformedBy [ prov:wasAttributedTo ]
    social:against user:74_69_116_x;
.

# Reverts against an editor (but not for another)
<http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/commit/712>
    rdfs:comment "Reverting vandalism by Special:Contributions/162.129.251.x.";
    social:against user:162_129_251_x;
.

# Reverts for another editor (but not against one)
<http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/commit/54>
    rdfs:comment "Reverted to revision xxxxxxxxx by Honoria; vandalism.";
    social:supports user:Honoria;
.

# Reverts both against an editor AND for another
<http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/commit/640>
    rdfs:comment "Reverted 1 edit by 82.152.249.x identified as vandalism to last revision by Genoveva.";
    social:against  user:82_152_249_x;
    social:supports user:Genoveva;
.
```

social:against and social:supports are subproperties of prov:used.

[IEEE-VAST-Challenge-2008-mc2-reverts-social](https://github.com/timrdf/ieeevis/tree/master/data/source/ieeevis-tw-rpi-edu/IEEE-VAST-Challenge-2008-mc2-reverts-social) implements the social:against/social:supports mockup above.

Next, [IEEE-VAST-Challenge-2008-mc2-reverts-social-tally](https://github.com/timrdf/ieeevis/tree/master/data/source/ieeevis-tw-rpi-edu/IEEE-VAST-Challenge-2008-mc2-reverts-social-tally) performs the [Content Preserving Group By](https://github.com/timrdf/vsr/wiki/Content-Preserving-Group-By). Here are its results with a lot of extraneous self-documentation to show how it ties back to the previous datasets:

```
prefix rdfs:    <http://www.w3.org/2000/01/rdf-schema#>
prefix prov:    <http://www.w3.org/ns/prov#>
PREFIX sio:     <http://semanticscience.org/resource/>
prefix user:    <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15/user/>
prefix reverts: <http://ieeevis.tw.rpi.edu/source/ieeevis-tw-rpi-edu/dataset/IEEE-VAST-Challenge-2008-mc2-reverts/vocab/>
prefix social:  <http://ieeevis.tw.rpi.edu/source/ieeevis-tw-rpi-edu/dataset/IEEE-VAST-Challenge-2008-mc2-reverts-social/vocab/>
prefix tally:   <http://ieeevis.tw.rpi.edu/source/ieeevis-tw-rpi-edu/dataset/IEEE-VAST-Challenge-2008-mc2-reverts-social-tally/vocab/>

select distinct ?reverter ?qType ?entity ?count
where {
  graph <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15> {
     ?revert prov:wasAssociatedWith ?reverter;
             rdfs:comment ?comment .
  }
  graph <http://ieeevis.tw.rpi.edu/source/ieeevis-tw-rpi-edu/dataset/IEEE-VAST-Challenge-2008-mc2-reverts/version/2014-Jun-20> { 
    ?revert a reverts:Revert
  }
  graph <http://ieeevis.tw.rpi.edu/source/ieeevis-tw-rpi-edu/dataset/IEEE-VAST-Challenge-2008-mc2-reverts-social/version/2014-Jun-21> {
    { ?revert social:supports ?supports }
    union 
    { ?revert social:against  ?against  }
  }
  graph <http://ieeevis.tw.rpi.edu/source/ieeevis-tw-rpi-edu/dataset/IEEE-VAST-Challenge-2008-mc2-reverts-social-tally/version/2014-Jun-22> {
    {?reverter tally:qualifiedAgainst  ?q }
    union
    {?reverter tally:qualifiedSupports ?q }
    ?q a ?qType;
       sio:count ?count;
       prov:entity ?entity .
    filter(?qType = tally:Against || ?qType = tally:Supports)
  }
}
group by ?reverter ?supports ?against
order by desc(?revert)
```

## Related Work

* http://wikipedia-edits.herokuapp.com/