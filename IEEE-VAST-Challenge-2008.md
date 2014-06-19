at http://ieeevis.tw.rpi.edu/sparql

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