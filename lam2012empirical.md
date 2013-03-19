Resources:

* Terms scoped by `gdoc` are from the [google doc](https://docs.google.com/document/d/1uSius4qLHHAERhUtuMrfJ5nMyE-X9cot3ewUdZfR0lQ/edit?authkey=CIjs31Q).
* Terms scoped by `table3` and `page1` are from the pdf of http://dx.doi.org/10.1109/TVCG.2011.279.

The hierarchy used:

* 2 top level scenario categories "Visualizations" and "Data analysis process" (`page1`, `table3`), which group
    * 7 scenarios (`page1`, `table3`), which group
        * 17 tags (`table3` and [google doc](https://docs.google.com/document/d/1uSius4qLHHAERhUtuMrfJ5nMyE-X9cot3ewUdZfR0lQ/edit?authkey=CIjs31Q)), which group
            * 361 publications ([google doc](https://docs.google.com/document/d/1uSius4qLHHAERhUtuMrfJ5nMyE-X9cot3ewUdZfR0lQ/edit?authkey=CIjs31Q)) -- the subset (of ~800 from 4 venues) that performed at least one evaluation.

An example of the hierarchical inferences that we need to make, using the only two papers from 1995:

```
CarriBre's paper is tagged:
gdoc:"6 (Exp)" == gdoc:"Usability/effectiveness - user experience" 
 -> gdoc:"6" == "Usability/effectiveness" 
    -> table3:"UP" == page1:"evaluating user performance" scenario 
       -> page1:"visualization" category
    -> table3:"UE" == page1:"evaluating user experience" scenario
       -> page1:"visualization" category
```

```
Burton's paper is tagged:
gdoc:8 == gdoc:"Perception and cognition" 
   -> table3:"UP" == page1:"Evaluating user performance" scenario 
      -> page1:"Visualization" category
```

```
  Year

  1    2         2    - : only one venue
  9    0         0    + : one or more venues
  9    0         1    * : all four venues
  5678901234567890123
  -------++++*****   InfoVis
         ++++*****-  EuroVis
             *****   VAST
         ++++*****   IVS

  11111113333444441  V
         333344444   e
         333344444   n
             44444   u
                     e
                     s
```