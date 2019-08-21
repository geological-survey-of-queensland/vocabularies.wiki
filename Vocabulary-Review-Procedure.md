## 1. Validate the vocabulary syntax
1. Validate that the vocabulary RDF file is in the correct TTL syntax. Using http://ttl.summerofcode.be/  
2. Validate that the vocabulary is properly formed in SKOS using http://labs.sparna.fr/skos-testing-tool/  

## 2. Verify that the vocabulary name is appropriate
1. Verify that the vocabulary name reflects the vocabulary content.
1. Use only plain English words. 
1. If the vocabulary is about GSQ-only concepts, then the name must start with "GSQ",  
  e.g. `GSQ Dataset Theme`.
1. If the vocabulary is about universal concepts, then do not prefix with "GSQ",  
  e.g. `Earth Science Data Category`.

## 3. Validate the vocabulary URI
1. Verify that the vocabulary URI is structured like this:  
  'http://' + `namespace` + '/' `ID`  
    a. Where `namespace` is the Linked data Working Group Definitional Item namespace, `http://linked.data.gov.au/def/`   
        e.g. `http://linked.data.gov.au/def/gsq-dataset-theme`  
1. The vocab `ID` within its URI must be:  
  a. All lower case ASCII characters - letters and numbers only  
  b. No spaces - use hyphens in place of spaces  
  e.g. `earth-science-data-category`  

## 4. Validate the RDF prefix
1. Validate that a RDF prefix is declared for the vocabulary and is in the format:  
'@prefix ' + `prefix` + ' : ' + '<' + `vocab-URI` + '/> .'  
  e.g. `@prefix gsqtheme: <http://linked.data.gov.au/def/gsq-dataset-theme/> .`  
2. Verify that the prefix is letters only and as short as possible (max 8 characters)  
3. The prefix declaration must use the vocab URL with a trailing slash.  

## 5. Validate the Concept Scheme
1. The vocabulary must include one and only one concept scheme.  
1. The concept scheme must be described in the form:  
```
gsqtheme:conceptScheme a skos:ConceptScheme ;
    skos:prefLabel "Geoscience Dataset Theme"@en ;
    skos:definition "A theme is used to categorise..."@en ;
    dcterms:created "2019-03-06"^^xsd:date ;
    dcterms:modified "2019-03-06"^^xsd:date ;
    [additional-properties] .
```
3. First line - Declaration:  
  a. The declaration must be of the form:  
  `prefix` + ":conceptScheme a skos:ConceptScheme ;"  
4. Second line - Vocab Title:  
  a. The `title` must be of the form:  
  'skos:prefLabel "' + `title` + '"@en ;'  
  e.g. `skos:prefLabel "Data Access Rights"@en ;`  
  b. The `title` must be in proper case (every word starts with a capital).  
5. Third line - Definition:  
  a. The `definition` must be of the form:  
  'skos:definition "' + `definition` + '"@en ;'  
  b. Use plain English to describe the content of the vocabulary.  
6. Fourth line - Created:  
  a. The `created` date must be the date that the vocabulary was created.  
  a. The `created` must be of the form:  
  'dcterms:created "' + `date` + '"^^xsd:date .'  
  e.g. dcterms:created "2019-03-06"^^xsd:date .  
  c. The date format must be in the form `YYYY-MM-DD`.   
  d. Note: You may use a `dateTime` instead of a `date` in the form `YYY-MM-DDTHH:MM:SS^^xsd:dateTime`  
7. Fifth line - Modified:  
  a. The `modified` date must be the date that the vocabulary was last modified.  
  a. The `modified` must be of the form:  
  'dcterms:modified "' + `date` + '"^^xsd:dateTime .'  
  e.g. dcterms:modified "2019-03-06"^^xsd:dateTime .  
  c. The date format must be in the form `YYYY-MM-DD`.  
8. Additional properties:
  a. Additional properties may be present after the five lines.  
  b. Allowed properties are:  
    1. `skos:historyNote` - describing the history of the vocabulary  
    2. `dcterms:source` - describing the source of the vocabulary  


