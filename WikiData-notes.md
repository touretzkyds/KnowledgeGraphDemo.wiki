Reasonator displays WikiData entries in human-readable custom formats: https://reasonator.toolforge.org/?q=Q4504
From the WikiData Query Service page, click on More Tools and select "For programmers".

***

Graph display: click on the "Table" in the nav bar above the search results, which brings up a pop-up menu. Scroll down to "Graph" at the very bottom. Sample graph display:
````
#defaultView:Graph
SELECT ?x ?r ?y WHERE {
  BIND (wd:Q91 AS ?x) .
  ?x ?r ?y  .
}
````

***
Property browser: from the WikIData Query Service page, click on More Tools and selection "Visualization", then scroll down to Propbrowse.
https://hay.toolforge.org/propbrowse/
Type "P105" in the search box and then click on ID twice to sort by ascending id.

***
See the MediaWiki API (MWAPI) for a complex search capability:
https://www.mediawiki.org/wiki/Wikidata_Query_Service/User_Manual/MWAPI

***
How to get all the properties of a node except for foreign language terms:
````
SELECT ?x ?r ?y  WHERE {
  BIND (wd:Q193327 as ?x).
  ?x ?r ?y FILTER (lang(?y) in ("", "en") || !isLiteral(?y))
  }
````

***
Explanation of wd/wdt/p/ps/pq namespaces:
https://stackoverflow.com/questions/36023098/querying-wikidata-difference-between-p-and-wdt-default-prefix