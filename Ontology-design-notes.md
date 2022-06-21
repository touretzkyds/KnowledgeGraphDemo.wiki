### Properties needed ###
* kgo:instanceOf (P31)
* kgo:subclassOf (P279)
* kgo:property (P1687)
* kgo:facetOf (P1269)
* kgo:taxonRank (P105)
* kgo:hasQuality (P1552)

### Classes needed ###
* boltz:Q34740 Genus
* boltz:Q427626 taxonomic rank
* boltz:Q252730 type species
* boltz:Q24017465 third-order class
* boltz:Q8269924 taxonomy
* boltz:Q4120621 (rank)

### Triples needed ###
Genus:
* boltz:Q34740 (Genus) kgo:instanceOf boltz:Q427626 (taxonomic rank)

Taxonomic rank:
* boltz:Q427626 (taxonomic rank) kgo:instanceOf boltz:Q24017465 (third-order class)
* boltz:Q427626 (taxonomic rank) kgo:facetOf boltz:Q8269924 (taxonomy)
* boltz:Q427626 (taxonomic rank) kgo:property kgo:taxonRank
* boltz:Q427626 (taxonomic rank) kgo:subclassOf boltz:Q4120621 (rank)