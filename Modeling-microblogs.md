### What is first

### What we will cover

[[IEEE VAST Challenge 2011]] models tweets with the following structure:

* ID – personal identifier of the individual posting the message
* Created_at – date and time of the post
* Location – latitude and longitude coordinates of the mobile device at the time of post
* Text – the posted message

```
ID,Created_at,Location,text
3,5/18/2011 13:26,42.22717 93.33772,this convention filled with technology could be better don't plan on leaving anytime soon
```

This page describes how to model that as Linked Data (10.3 million triples):

```
@prefix fabio:   <http://purl.org/spar/fabio/> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix wgs:     <http://www.w3.org/2003/01/geo/wgs84_pos#> .
@prefix prov:    <http://www.w3.org/ns/prov#> .
@prefix IEEE-VAST-Challenge-2011-mini-1: <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2011-mini-1/> .

<http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2011-mini-1/version/2011-Mar-30/microblog/2>
   a fabio:Micropost ;
   dcterms:creator <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2011-mini-1/version/2011-Mar-30/user/3> ;
   dcterms:created "2011-01-18T13:26:00-05:00"^^xsd:dateTime ;
   wgs:long "93.33772"^^xsd:decimal ;
   wgs:lat "42.22717"^^xsd:decimal ;
   prov:value "this convention filled with technology could be better don't plan on leaving anytime soon" ;
   dcterms:isReferencedBy
        IEEE-VAST-Challenge-2011-mini-1:microblogs ,
        <http://ieeevis.tw.rpi.edu/source/hcil-cs-umd-edu/dataset/IEEE-VAST-Challenge-2011-mini-1/version/2011-Mar-30> .
```


### Let's get to it

The tweet:

* Searching "[tweet](http://lov.okfn.org/dataset/lov/search/#s=tweet)" on LOV leads us to FABIO's class `http://purl.org/spar/fabio/Tweet` ([documentation](http://www.essepuntato.it/lode/http://purl.org/spar/fabio#d4e5376)), but we'll use the superclass `http://purl.org/spar/fabio/Micropost` because the challenge is intentionally agnostic to a particular brand.
* Make sure the prefix is defined at http://prefix.cc/fabio; up-vote the "slash" namespace over the "hash" namespace b/c that's what's documented on the page.

The creator:

* [DCTERMS creator](http://dublincore.org/documents/dcmi-terms/#terms-creator) is the best default for a creator.
* The creator is a person, via an account intermediary. It's important to make this distinction. For example, when an account gets hacked and starts sending people links to spam sites.
    * "[user account](http://lov.okfn.org/dataset/lov/search/#s=user%20account)" on LOV leads to `http://rdfs.org/sioc/ns#UserAccount`, whose documentation is at http://rdfs.org/sioc/spec/#term_UserAccount.
    * sioc:UserAccount is defined as a subclass of foaf:OnlineAccount, so it's inferred.

The creation date:

* [DCTERMS created](http://dublincore.org/documents/dcmi-terms/#terms-created) is the best default for a creation date. It's range is [date](http://dublincore.org/documents/2012/06/14/dcmi-terms/?v=elements#date), which "may be used to express temporal information at any level of granularity. Recommended best practice is to use an encoding scheme, such as the W3CDTF profile of ISO 8601 [W3CDTF]."

The message string:

* [prov:value](http://www.w3.org/ns/prov#value) suits; see [documentation](http://www.w3.org/TR/prov-o/#value).