Reasonator displays WikiData entries in human-readable custom formats: https://reasonator.toolforge.org/?q=Q4504
From the WikiData Query Service page, click on More Tools and select "Programmers".

Graph display: click on the "Table" in the nav bar above the search results, which brings up a pop-up menu. Scroll down to "Graph" at the very bottom. Sample graph display:
````
#defaultView:Graph
SELECT ?x ?r ?y WHERE {
  BIND (wd:Q91 AS ?x) .
  ?x ?r ?y  .
}
````