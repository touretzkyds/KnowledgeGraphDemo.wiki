### Properties needed ###
* kgo:instanceOf (P31)
* kgo:subclassOf (P279)
* kgo:associatedProperty (P1687)
* kgo:facetOf (P1269)
* kgo:taxonRank (P105)
* kgo:hasQuality (P1552)
* kgo:wikidataProperty

kgo:instanceOf
* kgo:wikidataProperty "P31"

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

Taxonomic rank: boltz:Q427626
* kgo:instanceOf boltz:Q24017465 (third-order class)
* kgo:facetOf boltz:Q8269924 (taxonomy)
* kgo:associatedProperty kgo:taxonRank
* kgo:subclassOf boltz:Q4120621 (rank)
* schema:description "level in a taxonomic hierarchy"
* rdfs:label "taxonomic rank"

third-order class: boltz:Q24017465
* kgo:instanceOf boltz:Q24027474 (fourth-order class)
* kgo:subclassOf boltz:Q23959932 (fixed-order class)
* schema:description "metaclass whose instances are classes of classes of individual"
* rdfs:label "third-order class"
