```
select count(distinct ?submission)
where {
  graph ?g {
    ?submission a <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/visual-analytics-benchmark-repository/vocab/Submission>
  }
}
```