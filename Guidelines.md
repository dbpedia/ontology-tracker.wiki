***
**Note:** the guidelines are currently under discussion, please use the issue tracker to make comments.
***

The guidelines are developed as a question catalogue in order to keep it compatible with other ontologies. The questions will state several options and we are indicating which decision was taken for the DBpedia Ontology and why.

# Language
* `Must` produces errors, `Should` warnings  


# Guideline catalogue
## External vocabularies
* Which external vocabularies are allowed in DBpedia?

RDFS, OWL, SKOS, DC, PROV, GEORSS, WGS84, FOAF

* Are all properties allowed from these Vocabs or only specific ones?

FOAF -> depiction, isPrimaryTopicOf, homepage

## Class structure
* Which are the only top level classes allowed?

Activity, Agent, Concept, CommunicationSystem, Condition, Event, PhysicalThing, Place, TimePeriod

* Which classes must not be subclassed:

Person -> add Professions where? under condition?

* Monohierarchical tree vs. Polyhierarchy (Must classes have only one superclass?)

Yes

## Property structure
* Monohierarchical tree vs. Polyhierarchy (Must properties have only one superproperty?)

Yes

* If rdfs:domain and range exist, properties must not have complex values, i.e. only one class from dbo:namespace?

Yes 

* Properties should/must have at least one rdfs:domain and rdfs:range (no missing values)?

Should

## Label and comment policy and multilinguality
* Should/must each class and property have at least one English label and comment?

Must

* Should several rdfs:label for the same language be allowed or should skos:prefLabel/altLabel be used for alternatives ?

SKOS

* Which property is used to give a human readable definition (definitory property)? 

rdfs:comment

* Should definitory properties in several language be in sync with the English one? (Assuming English is the normative and others are translations).

Yes

* Which property is used for extended documentation on classes/properties?

dcterms:description

* What is the structure of the values of the definitory property?

TODO free text explanation

* What is the structure of the values of the extended documentation?

TODO markdown with the following content
  




