### Properties needed ###
* kgo:instanceOf (P31)
* kgo:subclassOf (P279)
* kgo:associatedProperty (P1687)
* kgo:facetOf (P1269)
* kgo:taxonRank (P105)
* kgo:hasQuality (P1552)
* kgo:wikidataProperty

### Example property definition ###
kgo:taxonRank
* kgo:wikidataProperty "P105"
* rdf:type rdf:Property
* rdfs:label "taxon rank"
* rdfs:range boltz:Q427626 (taxonomic rank)

### Classes needed ###
* boltz:Q34740 Genus
* boltz:Q427626 taxonomic rank
* boltz:Q252730 type species
* boltz:Q24017465 third-order class
* boltz:Q8269924 taxonomy
* boltz:Q4120621 rank

### Triples needed ###
Genus: boltz:Q34740
* kgo:instanceOf boltz:Q427626 (taxonomic rank)
* kgo:nextHigherRank boltz:Q3965313 (subtribe)
* kgo:nextLowerRank boltz:Q3238261 (subgenus)
* skos:definition "taxonomic rank used in the biological classification of living and fossil organisms, and viruses"

**Also add all the other ranks from Domain down to Species**

Taxonomic rank: boltz:Q427626
* kgo:instanceOf boltz:Q24017465 (third-order class)
* kgo:facetOf boltz:Q8269924 (taxonomy)
* kgo:associatedProperty kgo:taxonRank
* kgo:subclassOf boltz:Q4120621 (rank)
* skos:definition "level in a taxonomic hierarchy"
* rdfs:label "taxonomic rank"

third-order class: boltz:Q24017465
* kgo:instanceOf boltz:Q24027474 (fourth-order class)
* kgo:subclassOf boltz:Q23959932 (fixed-order class)
* skos:definition "metaclass whose instances are classes of classes of individual"
* rdfs:label "third-order class"

**Also add first, second, and fourth-order class**