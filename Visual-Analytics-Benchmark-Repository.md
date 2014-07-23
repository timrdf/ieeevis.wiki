### What is first

* HCIL maintains a list of Visual Analytics benchmarks at http://hcil2.cs.umd.edu/newvarepository/benchmarks.php ([situated](https://github.com/timrdf/ieeevis/tree/master/data/source/hcil-cs-umd-edu/visual-analytics-benchmark-repository)).
* An earlier listing is at http://www.cs.umd.edu/hcil/semvast/ ([situated](https://github.com/timrdf/ieeevis/tree/master/data/source/hcil-cs-umd-edu/semvast)).

### What we will cover

HCIL's [Visual Analytics Benchmark Repository](http://hcil2.cs.umd.edu/newvarepository/benchmarks.php) nicely organizes the history of the Infovis and VAST challenges and appears to be on the path to generalize by gathering more types of "benchmarks" beyond the yearly challenges. However, the site does not make the information easily accessible for machine interpretation and subsequent re-purposing. As it stands, anyone interested in re-purposing the information must individually "scrape" the site so that they can process it into other views. I'm pretty good at scraping, but it still took me about three full days to get a satisfactory [machine-representable version of the site](http://ieeevis.tw.rpi.edu/graph/http/ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/visual-analytics-benchmark-repository/version/wget) (`vast-benchmarks.graffle` provides an overview of some of the key portions of this dataset). Those three days could have been much better spent analyzing and extending the information, instead of being wasted trying to just **get** the original data and re-discovering (or re-inventing) the underlying data model that the site exhibits. And, I wasn't able to get all of the information, because it was just too hard to get. For example, I had to let the "contact information" go, even though it would have been interesting to analyze.

While it would be much nicer if the site followed [Linked Data principles](http://5stardata.info/) (in short, it avoids "scraping"), asking a publisher to adopt Linked Data is always a tough sell. So, I stick to suggesting some simple tweaks to the existing system that would make the content a little more accessible for machine interpretation and subsequent re-purposing. After these simple changes, a subsequent iteration could graduate the site to being RDFa enabled.

Standard ways to make it easier for clients to access the data hiding behind and within your site:
* [Content negotiation](http://www.w3.org/TR/cooluris/#conneg) allows clients to request different representations of a URL request, instead of the "usual default" HTML. The client can request -- and hopefully the server will oblige -- a data-friendly format (JSON, RDF, CSV, etc.) directly and bypass the HTML clutter.
* If the server ignores this request and returns HTML anyway, the server could use [RDFa](http://www.w3.org/TR/xhtml-rdfa-primer/) as a way to sneak the data into HTML. A client passes the HTML+RDFa through an RDFa parser to get at the data hidden directly in the HTML.
* If the server doesn't want to bother changing its HTML generation, it can alternatively use the [HTML link @rel="alternate"](http://www.w3schools.com/tags/tag_link.asp) markup to point clients to a "pure data" version of the content on the page.

#### Five simple recommendations for the site

##### Recommendation 1: Use meaningful @class styles

Currently, http://hcil2.cs.umd.edu/newvarepository/benchmarks.php formats a "benchmark group" like the following. (They call benchmark groups "provenance", but we think that's a bit ambiguous)

```
            <div style="clear:both; width:100%;">
               <div id="VAST2013" name="VAST2013"
                    style="float:left; width:50%; height:100%; padding-bottom:20px;">
                  <b style="font-size:16px;">VAST Challenge 2013</b>
```

Specifying style classes makes it much easier to reliably focus scraping code. For example, the class `benchmark-group` would make it much easier and reliable to get the list with an XPath such as `//html:div[@class='benchmark-group']`, their identifiers with `//html:div[@class='benchmark-group']/@id`, and their titles with `//html:div[@class='benchmark-group']/html:b[@class='title']`. The current HTML markup would change to:

```
            <div style="clear:both; width:100%;">
               <div id="VAST2013" name="VAST2013"
                    class="benchmark-group">   <!-- we replaced the @style -->
                  <b class="title">VAST Challenge 2013</b> <!-- we replaced style="font-size:16px;" -->
```


##### Recommendation 2: Assign IDs to each of the entities described

It was nice to see that the benchmark groups already had `@id`s,  e.g. "VAST2013" in:

```
            <div style="clear:both; width:100%;">
               <div id="VAST2013" name="VAST2013"
                    style="float:left; width:50%; height:100%; padding-bottom:20px;">
                  <b style="font-size:16px;">VAST Challenge 2013</b>
```

Unfortunately it stopped there. No `@id`s for benchmarks themselves, nor for the submissions to those benchmarks ("uses of" in their terminology), nor for the people responsible for the benchmarks or the submissions.

Without `@id`s, it's hard to reliably reference these entities across pages. For example, the [main page](http://hcil2.cs.umd.edu/newvarepository/benchmarks.php) groups the [mc1 benchmark](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202013/challenges/MC1%20-%20Box%20Office%20VAST%20-%20Predictive%20Visual%20Analytics/) into "VAST2013", and the mc1 benchmark page lists its submissions. To get a complete picture, we need to combine these views. But, how do we, as scraping clients, reliably reference "vast 2013's mc1 benchmark" from each of these pages? Without the server telling us, each client has to make a best guess -- and those guesses will differ (we chose "[/vast2013/mc1_-_box_office_vast_-_predictive_visual_analytics](http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/visual-analytics-benchmark-repository/vast2013/mc1_-_box_office_vast_-_predictive_visual_analytics)"). It's better if the server just tells us how to refer to "vast 2013's mc1 benchmark". (Note, in the Linked Data world, it would just be the page URL without any "ID" indirection.)

##### Recommendation 3: Structure benchmark attributes with description lists

A benchmark (e.g. [VAST 2009 Grand Challenge](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202009/challenges/Grand%20Challenge%202009/)) has attributes "Provenance" (which we consider a "group"), title, description, data access URL, solution access URL, a list of contacts, and a list of "uses" i.e. submissions. All of these are a bit unwieldy to extract from the page. Below are the XPaths that we ended up using in [our scraper](https://github.com/timrdf/ieeevis/blob/master/data/source/hcil-cs-umd-edu/visual-analytics-benchmark-repository/src/benchmark.xsl), which took a while to get right and aren't very reliable if the page changes.

```
<xsl:variable name="group-id"          select="substring-after(//html:a[contains(preceding-sibling::text()[1],'Provenance:')]/@href,'#')"/>
<xsl:variable name="title"             select="normalize-space(//html:b[contains(preceding-sibling::text()[1],'Title:')]/text())"/>
<xsl:variable name="description"       select="html:text(//html:div[.='Description:']/following-sibling::html:div)"/>
<xsl:variable name="description-links" select="html:anchor-hrefs(//html:div[.='Description:']/following-sibling::html:div//html:a,'')"/>
<xsl:variable name="dataset-link"      select="//html:div[.='Dataset available at:']/following-sibling::html:div//html:a/@href"/>
<xsl:variable name="solution-link"     select="//html:div[.='Solution:']/following-sibling::html:div//html:a/@href"/>
```

The XPaths above have to stab into the following structure. Look for "Provenance:" and "Title".

```
         <div id="text_all">
            <div id="local">Benchmark Details</div>
            <br style="clear:both;" clear="none"/>
            <br style="clear:both;" clear="none"/>

            <div style="width:100%; display:inline-block;">
               <div style="width:100%; font-size:18px; text-align:left; clear:both;">
Provenance: <a href="/newvarepository/benchmarks.php#VAST2009" shape="rect">VAST
Challenge 2009</a>
                  <br clear="none"/>
               </div>
               <div style="width:100%; font-size:18px; text-align:left; clear:both;">
Title: <b>MC3 - Video Analysis</b>
                  <br clear="none"/>
               </div>
            </div>
```

A [description list](http://www.w3schools.com/tags/tag_dl.asp) would make this much easier to grab each of the attributes, with XPaths such as `//html:dt[.='Provenance']/following-sibling::html:dd[1]`:

```
<dl>
  <dt>Provenance</dt>
  <dd>
      <a href="/newvarepository/benchmarks.php#VAST2009" shape="rect">VAST Challenge 2009</a>
  </dd>

  <dt>Title</dt>
  <dd>MC3 - Video Analysis</dd>
</dl>
```

##### Recommendation 4: Structure contact information with typed spans

The [tidy'ed](http://en.wikipedia.org/wiki/HTML_Tidy) contact information for [2009 Grand Challenge](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202009/challenges/Grand%20Challenge%202009/) is currently formatted using `<br>` elements to delimit each "person[email] + affiliation" as shown below:

```
<div style="width:100%; display:inline-block;">
   <div style="float:left; width:20%;">Contacts:</div>
   <div style="float:left; width:80%;">
      <a href="mailto:grinstein@cs.uml.edu" shape="rect">Georges Grinstein</a>, 
University of Massachusetts Lowell<br clear="none"/>
      <a href="mailto:plaisant@cs.umd.edu" shape="rect">Catherine Plaisant</a>, HCIL,
University of Maryland<br clear="none"/>
Jean Scholtz, Pacific Northwest National Laboratory<br clear="none"/>
Mark Whiting, Pacific Northwest National Laboratory<br clear="none"/>
   </div>         
</div>  
```

If the email addresses weren't involved, then splitting by the `<br>` wouldn't be too bad. But then, we have to parse out the person from the affiliation. Which isn't terrible, but are we willing to bet that we won't run into a "Last, First, Affiliation" record where the comma is ambiguous? If the server *knows* these values, it should pass that structure along to the client instead of forcing the client to reverse engineer it. The following is only a sketch of a format that would ease consumption. This is a half-step away from valid RDFa, but that isn't our objective at the moment...

```
<div class="contacts"> <!-- Replaced style="width:100%; display:inline-block;" -->
   <div style="float:left; width:20%;">Contacts:</div>

   <div class="contact">
      <a href="mailto:grinstein@cs.uml.edu" shape="rect">
        <span class="name">Georges Grinstein</span>
      </a>,          
      <span class="affiliation">University of Massachusetts Lowell</span>
   </div>         

   <div class="contact">
      <a href="mailto:plaisant@cs.umd.edu" shape="rect">
         <span class="name">Catherine Plaisant</span>
      </a>,  
      <span class="affiliation">HCIL, University of Maryland</span>
   </div>         

   <div class="contact">
       <span class="name">Jean Scholtz</span>, 
       <span class="affiliation">Pacific Northwest National Laboratory</span>
   </div>         

   <div class="contact">
      <span class="name">Mark Whiting</span>, 
      <span class="affiliation">Pacific Northwest National Laboratory</span>
   </div>         
</div>  
```

##### Recommendation 5: Structured submission forms

This last recommendation isn't about what the site currently offers, but how the submission form of future challenges can be tweaked to facilitate automated access to their structure.

The submission form is part of the [current challenge instructions](http://vacommunity.org/VAST+Challenge+2014%3A+Submission+Instructions), and submitters must provide their names, affiliations, tools used, person hours spent. If those portions of the page had markup similar to those suggested above, the data could be automatically extracted. Ideally, it would be RDFa compliant, but that's a tall order especially since the current form is a Microsoft Word HTML flavored document.

It might be that those attributes are consistently formatted in the HTML submission forms over the past years, but I'm not going to bet on it and can't afford to develop another scraper to find out.

Perhaps future submissions can be done on a web site? easychair.org might be a reasonable option, and I think provides its metadata in reasonable export formats.

### Bugs on the site

* http://hcil2.cs.umd.edu/newvarepository/InfoVis%20Contest%202007/challenges/InfoVis%20Goes%20to%20the%20Movies/ lists all of the VAST 2007 submissions (about Global Ways plots), not the InfoVis submissions (about movies).
* BELIV 12 paper says 6 teams in VAST 2006, but [2006](http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202006/challenges/Grand%20Challenge%202006/) lists only 3.
* http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202010/challenges/Grand%20Challenge%202010/entries/DMWS-MTA%20SZTAKI 403s
* http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202010/challenges/Grand%20Challenge%202010/entries/Palantir%20Technologies/ 403s
* http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202011/challenges/Grand%20Challenge%202011/entries/Pennsylvania%20State%20University/ 403s.
* http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202011/challenges/Grand%20Challenge%202011/entries/UNCC/ 403s.
* http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202011/challenges/Grand%20Challenge%202011/entries/University%20of%20Konstanz/ 403s
* http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202010/challenges/MC2%20-%20Characterization%20of%20Pandemic%20Spread/entries/DMWS-MTA%20SZTAKI 403s


#### Pages with 403 data access

* http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202010/challenges/MC2%20-%20Characterization%20of%20Pandemic%20Spread/
* http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202010/challenges/MC3%20-%20Tracing%20the%20Mutations%20of%20a%20Disease/

The above two can be found from http://hcil.cs.umd.edu/localphp/hcil/vast10/index.php


* http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202009/challenges/MC1%20-%20Badge%20and%20Network%20Traffic/
* http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202009/challenges/MC2%20-%20Social%20Network%20and%20Geospatial/
* http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202009/challenges/MC3%20-%20Video%20Analysis/

The above three can be found from http://hcil.cs.umd.edu/localphp/hcil/vast/index.php/register

* http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC1%20-%20Wiki%20Editors/
* http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC3%20-%20Cell%20Phone%20Calls/
* http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202008/challenges/MC4%20-%20Evacuation%20Traces/

2008's can be found from http://www.cs.umd.edu/hcil/VASTchallenge08/register.html

403 submissions:
* http://hcil2.cs.umd.edu/newvarepository/VAST%20Challenge%202007/challenges/Grand%20Challenge%202007/entries/NCSA,%20University%20of%20Illinois%20Urbana%20Champaign

### What is next

* See the BELIV workshop CFP: http://beliv.cs.univie.ac.at/call.php
* We analyzed the Wiki Editor analysis from [[IEEE VAST Challenge 2008]].