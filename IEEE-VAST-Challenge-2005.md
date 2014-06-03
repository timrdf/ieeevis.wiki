### What is first

* [[Visual Analytics Benchmark Repository]]'s entry for [InfoVis 2005 Challenge](http://hcil2.cs.umd.edu/newvarepository/InfoVis%20Contest%202005/challenges/Technology%20Trends%20in%20the%20United%20States/)

### What we will cover

This page investigates how to reproduce any of the analyses performed during the 2005 InfoVis challenge, whose original dataset is not available.

### Let's get to it

#### Information model

What information model did the analysts work with? Since we don't have the data, we have to sleuth around.

87,659 Technology companies ([entry page](http://www.cs.umd.edu/hcil/InfovisRepository/contest-2005/info.html))
* year founded ([entry page](http://www.cs.umd.edu/hcil/InfovisRepository/contest-2005/info.html))
* founded location (city, state, zip) ([entry page](http://www.cs.umd.edu/hcil/InfovisRepository/contest-2005/info.html))
* sales in millions
    * in each year 1989-2003, ([entry page](http://www.cs.umd.edu/hcil/InfovisRepository/contest-2005/info.html))
* employment in each year 1989-2003, ([entry page](http://www.cs.umd.edu/hcil/InfovisRepository/contest-2005/info.html))
* primary industry (from NAICS), ([entry page](http://www.cs.umd.edu/hcil/InfovisRepository/contest-2005/info.html))
    * (chemicals, energy, MED=medical, software, etc.) ([entry page](http://www.cs.umd.edu/hcil/InfovisRepository/contest-2005/info.html))
* and product types (from NAICS) ([entry page](http://www.cs.umd.edu/hcil/InfovisRepository/contest-2005/info.html))

Region
* zip code ([entry page](http://www.cs.umd.edu/hcil/InfovisRepository/contest-2005/info.html))
* lat ([entry page](http://www.cs.umd.edu/hcil/InfovisRepository/contest-2005/info.html))
* long ([entry page](http://www.cs.umd.edu/hcil/InfovisRepository/contest-2005/info.html))

#### Alternative sources

* http://www.census.gov/cgi-bin/sssd/naics/naicsrch?chart=2012 only has the identifiers and their titles.
* http://datahub.io/dataset?q=NAICS lists 5 datasets.
* http://catalog.data.gov/dataset?q=NAICS&sort=score+desc%2C+name+asc lists 1,725 datasets.

#### Discussions

* https://github.com/dobtco/NAICS/issues/1

### What is next