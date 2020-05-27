## 1. Validate the vocabulary syntax
1. Validate that the vocabulary RDF file is in the correct TTL syntax. Using http://ttl.summerofcode.be/  
2. Format the TTL using Skosify http://demo.seco.tkk.fi/skosify/skosify
3. Perform high detail disjoint check on vocabulary content using http://labs.sparna.fr/skos-testing-tool/result

## 2. Verify that the vocabulary name is appropriate
1. Verify that the vocabulary name reflects the vocabulary content.
2. Use only plain English words. 
3. If the vocabulary is about GSQ-only concepts, then the name must start with "GSQ",  
  e.g. `GSQ Dataset Theme`.
4. If the vocabulary is about universal concepts, then do not prefix with "GSQ",  
  e.g. `Earth Science Data Category`.

## 3. Validate the vocabulary URI
1. Verify that the vocabulary URI is structured like this:  
  'http://' + `namespace` + '/' `ID`  
    * Where `namespace` is the Linked data Working Group Definitional Item namespace, `http://linked.data.gov.au/def/`   
        e.g. `http://linked.data.gov.au/def/gsq-dataset-theme`  
2. The vocab `ID` within its URI must be:  
    * All lower case ASCII characters - letters and numbers only  
    * No spaces - use hyphens in place of spaces  
  e.g. `earth-science-data-category`  
3. Validate that the vocabulay URI _does not_ have a trailing slash.  

## 4. Validate the RDF prefix
1. Validate that a RDF prefix is declared for the vocabulary and is in the format:  
'@prefix ' + `prefix` + ' : ' + '<' + `vocab-URI` + '/> .'  
  e.g. `@prefix gsqtheme: <http://linked.data.gov.au/def/gsq-dataset-theme/> .`  
2. Verify that the prefix is letters only and as short as possible (max 8 characters)  
3. The prefix declaration must use the vocab URL with a trailing slash.  

## 5. Validate the Concept Scheme
1. The vocabulary must include one and only one concept scheme.  
2. The concept scheme must be described in the form:  
```
<http://linked.data.gov.au/def/gsq-dataset-theme> a owl:Ontology , skos:ConceptScheme ;
    dct:created "2019-10-02T15:00:47"^^xsd:dateTime ;
    dct:creator <http://linked.data.gov.au/org/gsq> ;
    dct:modified "2019-10-09T15:16:00"^^xsd:dateTime ;
    dct:publisher <http://linked.data.gov.au/org/gsq> ;
    dct:source "Developed by the Geological Survey of Queensland." ;
    skos:definition "A list of broad thematic descriptions of datasets created, received, and held by the Geological Survey of Queensland."@en ;
    skos:prefLabel "GSQ dataset themes"@en .
```
3. First line - Declaration:  
    * The declaration must be of the form:  
  `URI` + "a owl:Ontology , a skos:ConceptScheme;"  
4. Vocab Title:  
    * The `title` must be of the form:  
  'skos:prefLabel "' + `title` + '"@en ;'  
  e.g. `skos:prefLabel "GSQ dataset themes"@en ;`  
    * The `title` must be in proper case (every word starts with a capital).  
5. Definition:  
    * The `definition` must be of the form:  
  'skos:definition "' + `definition` + '"@en ;'  
    * Use plain English to describe the content of the vocabulary.  
6. Created:  
    * The `created` date must be the date that the vocabulary was created.  
    * The `created` must be of the form:  
  'dct:created "' + `date` + '"^^xsd:date .'  
  e.g. dct:created "2019-03-06"^^xsd:date .  
    * The date format must be in the form `YYYY-MM-DD`.   
    * Note: You may use a `dateTime` instead of a `date` in the form `YYY-MM-DDTHH:MM:SS^^xsd:dateTime`  
7. Modified:  
    * The `modified` date must be the date that the vocabulary was last modified.  
    * The `modified` must be of the form:  
  'dct:modified "' + `date` + '"^^xsd:dateTime .'  
  e.g. dct:modified "2019-03-06"^^xsd:dateTime .  
    * The date format must be in the form `YYYY-MM-DD`.  
8. Additional properties:
    * Additional properties may be present after the five lines. Allowed properties are:  
    1. `skos:historyNote` - describing the history of the vocabulary  
    2. `dcterms:source` - describing the source of the vocabulary  
    3. `dcterms:creator` - identifying the person or entity that created the vocabulary
    3. `dcterms:publisher` - identifying the person or entity that published the vocabulary

## 6. Validate the Concepts
1. The vocabulary must include at least two concepts.  
2. Each concept must be described in the form:  
```
gsqth:administrative-data a skos:Concept ;
    skos:definition "Ancillary information regarding the administration of Queensland Resources such as administrative boundaries, resource permits, legislation, and information about organisations such as DNRME and GSQ."@en ;
    skos:inScheme <http://linked.data.gov.au/def/gsq-dataset-theme> ;
    skos:prefLabel "Administrative data"@en ;
    skos:topConceptOf <http://linked.data.gov.au/def/gsq-dataset-theme> .
    [additional-properties] .
```
3. First line - Declaration:  
    * The declaration must be of the form:  
  `prefix` + ":concept a skos:Concept ;"  
4. Concept preferred label:  
    * The `prefLabel` must be of the form:  
  'skos:prefLabel "' + `label` + '"@en ;'  
  e.g. `skos:prefLabel "Open file"@en ;`  
    * The `title` must be in sentence case (First word starts with a capital).  
5. Definition:  
    * The `definition` must be of the form:  
  'skos:definition "' + `definition` + '"@en ;'  
    * Use plain English to describe the concept.  
6. In Scheme:  
    * The `inScheme` must be of the form:  
  'skos:inScheme ' + `URI` + ' ;' 
6. Top Concept Of or Broader:  
    * The `topConceptOf` must be of the form:  
  'skos:topConceptOf ' + `URI` + ' ;'  
    * topConceptOf must not be present for narrower concepts.
    * The `Broader` must be of the form:  
  'skos:broader ' + `prefix` + 'broader concept' + ;'  
7. Additional optional properties may be present. Allowed properties are:  
   1. Created:  
      * The `created` date must be the date that the concept was created.  
      * The `created` must be of the form:  
      'dct:created "' + `date` + '"^^xsd:date .'  
      e.g. dct:created "2019-03-06"^^xsd:date .  
      * The date format must be in the form `YYYY-MM-DD`.   
      * Note: You may use a `dateTime` instead of a `date` in the form `YYY-MM-DDTHH:MM:SS^^xsd:dateTime`  
   2. Modified:  
      * The `modified` date must be the date that the concept was last modified.  
      * The `modified` must be of the form:  
      'dct:modified "' + `date` + '"^^xsd:dateTime .'  
      e.g. dct:modified "2019-03-06"^^xsd:dateTime .  
      * The date format must be in the form `YYYY-MM-DD`.  
   3. Labels (see https://www.w3.org/TR/skos-reference/#labels):  
      * skos:altLabel, skos:hiddenLabel  
   4. Notes (see https://www.w3.org/TR/skos-reference/#notations):  
      * skos:example, skos:historyNote, skos:changeNote  
   5. Semantic relations (see https://www.w3.org/TR/skos-reference/#semantic-relations):  
      * skos:broader, skos:narrower, skos:related  
   5. Mapping properties (see https://www.w3.org/TR/skos-reference/#mapping):  
      * skos:closeMatch, skos:exactMatch, skos:broadMatch, skos:narrowMatch, skos:relatedMatch  

## 7. Validate Concept Labels
1. Validate that labels meet following rules:  
  a. **skos:prefLabel:** Only one prefLabel per language.  
  b. **skos:altLabel**: Where the concept has legitimate and common synonyms, use skos:altLabel.  
  c. **skos:hiddenLabel**: Where the concept has synonyms that are colloquial, vernacular, or slang, use skos:hiddenLabel.  
```
footwear:thongs a skos:Concept;
  skos:prefLabel "thongs"@en;
  skos:altLabel "flip flops"@en;
  skos:hiddenLabel "jandal"@en;
  skos:scopeNote "Used for footwear"@en.
```
2. Validate that labels are unique to a single concept e.g. Concept X cannot have an altLabel "Example" if Concept Y has an altLabel, prefLabel or hiddenLabel of "Example"

## 8. Validate Concept Notes
1. **skos:definition**: Check that all concepts have a skos:definition in English @en - a complete explanation of the intended meaning of a concept. Check definitions use plain English, contains correct capitalisation and punctuation, contains no colloquialisms or abbreviations, and is able to be comprehended by the reader. e.g.  
```
skos:definition "The process of storing and retrieving information in all fields of knowledge."@en.
```
2. **skos:example**: Check if the concept requires a skos:example to supply an example of the use of a concept.  
```
ex:organisationsOfScienceAndCulture
skos:example "Academies of science, general museums, world fairs."@en.
```
3. **skos:historyNote**: Request that a history note be used when required to describe significant changes to the meaning or the form of a concept:
```
ex:childAbuse 
skos:historyNote "Estab. 1975; heading was: Cruelty to children [1952-1975]"@en.
```
4. **skos:changeNote:** Request that a change note be used when required to document fine-grained changes to a concept, for the purposes of administration and maintenance:
```
ex:tomato skos:changeNote "Moved from under 'fruits' to under 'vegetables' by Horace Gray"@en.
```

## 9. Validate Collections
1. Check that the collection is in the format:  
```
data-access:closed-access-rights a skos:Collection ;
    skos:prefLabel "Closed access rights"@en
    skos:member data-access:embargoed,
                data-access:metadata-only,
                data-access:restricted .
``` 
2. Check if the collection members should be ordered.

## 10. SKOS Integrity Conditions
The [SKOS Reference document](https://www.w3.org/TR/skos-reference) includes integrity conditions. Integrity conditions are statements that help determine whether or not given data (for example, a vocabulary) are consistent with respect to the SKOS data model. 

### What is "disjoint"?
[Disjoint](https://en.wikipedia.org/wiki/Disjoint_sets) is a mathematical concept.  
* Two sets are said to be disjoint sets if they have no element in common.  
* Disjoint sets are said to be non-overlapping or non-intersecting.  
* Disjoint sets are also said to be mutually exclusive or independent.

**1. skos:ConceptScheme is disjoint with skos:Concept**

This condition states that SKOS concept schemes, or groups of SKOS concepts, must not be on the same hierarchical level as SKOS concepts and vice versa. See https://www.w3.org/TR/skos-reference/#L1228

For example, in the veggie vocab, Vegetables is a skos:ConceptScheme. This means that Vegetables must not also be a skos:Concept and one of the concepts, like Lima Bean, may not be a skos:ConceptScheme.

**2. skos:prefLabel, skos:altLabel and skos:hiddenLabel are pairwise disjoint properties**

This condition states that no SKOS concept may be a member of more than one preferred label, alternate label, and hidden label. See https://www.w3.org/TR/skos-reference/#L1567

**3. A resource has no more than one value of skos:prefLabel per language tag**

This condition states that no SKOS concept may have more than one preferred label for each language tag. 
See https://www.w3.org/TR/skos-reference/#L1567

For example, the concept summer_squash has the preferred label of “Summer Squash” in English and of “Cucurbita pepo” in Latin, and there may not be any other preferred labels in English or Latin.

**4. skos:related is disjoint with the property skos:broaderTransitive**

This condition states that no two SKOS concepts may be connected by both related and broader transitive relationships. See https://www.w3.org/TR/skos-reference/#L2422

**5. skos:Collection is disjoint with each of skos:Concept and skos:ConceptScheme**

This condition states that SKOS collections, or labeled or ordered groups of SKOS concepts, must not be on the same hierarchical level as SKOS concepts and vice versa. For example, in the veggie vocab, Vegetables is a skos:Collection. This means that Vegetables must not also be a skos:Concept and one of the concepts, like Lima Bean, may not be a skos:Collection.

**6. skos:exactMatch is disjoint with each of the properties skos:broadMatch and skos:relatedMatch**

This condition states that no two SKOS concepts may be related by more than one of exact match, broader match, and related match. See https://www.w3.org/TR/skos-reference/#L5429

