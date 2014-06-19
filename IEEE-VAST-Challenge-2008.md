at http://ieeevis.tw.rpi.edu/sparql

### List of editors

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

### Reverts

[Beijing](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Beijing%20University%20-%20GeoTemporalNet/) looked at a 

```
We focus on 2 kinds of sentence structures:
the first kind is 'revert sb1 to sb2';
the second kind is 'undo sb1'. 

By the first sentence structure, we can know that the contributor is against sb1 and supports sb2.
By the second sentence structure, we can know that the contributor is against sb1. 

There are some synonyms and abbreviations for the keywords 'revert' and 'undo'. 

The synonyms and abbreviations of the keyword 'revert' in the Wikipedia's Paraiso page are:
'reverted', 'rv', 'rv.', 'rv/v' and 'rvv'. 

The synonyms and abbreviations of the keyword 'undo' in the Wikipedia's Paraiso page are: 'undid'.
```

They offer the following pro/con network among editors:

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

### Most 

[Penn State](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/entries/Pennsylvania%20State%20University%20-%20NEVAC/) points out that "Among 387 users, most users only made one edit."

```
PREFIX prov: <http://www.w3.org/ns/prov#>
prefix vocab: <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/vocab/>

select ?user (count(distinct(?commit)) as ?c)
where {
  graph <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2008-mc2/version/2008-Mar-15> { 
    ?commit prov:wasAssociatedWith ?user .
    ?user ?p ?o 
  }
}
group by ?user
order by desc(?c)
```