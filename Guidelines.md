***
**Note:** the guidelines are currently under discussion, please use the issue tracker to make comments.

***

The guidelines are developed as a question catalogue in order to keep it compatible with other ontologies. The questions will state several options and we are indicating which decision was taken for the DBpedia Ontology and why.  

# Guideline catalogue
## External vocabularies
* Which external vocabularies are allowed in DBpedia?
RDFS, OWL, SKOS, DC, PROV, GEORSS, WGS84, FOAF
* Are all properties allowed from these Vocabs or only specific ones?
FOAF -> depiction, isPrimaryTopicOf, homepage

## Class structure
* Which are the only top level classes allowed?
Activity, Agent, Concept, CommunicationSystem, Condition, Event, PhysicalThing, Place, TimePeriod

* Which classes should not be subclassed:
Person -> add Professions where? under condition?

## Label policy
