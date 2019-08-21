## 1. Validate the vocabulary syntax
1. Validate that the vocabulary TTL file is in the correct RDF syntax. Using http://ttl.summerofcode.be/  
2. Validate that the vocabulary is properly formed in SKOS using http://labs.sparna.fr/skos-testing-tool/  

## 2. Verify that the vocabulary name is appropriate
1. Verify that the vocabulary name reflects the vocabulary content.
1. Use only plain English words. 
1. If the vocabulary is about GSQ-only concepts, then the name must start with "GSQ", e.g. `GSQ Dataset Theme`.
1. If the vocabulary is about universal concepts, then do not prefix with "GSQ", e.g. `Earth Science Data Category`.

## 3. Validate the vocabulary URI
1. Verify that the vocabulary URI is structured like this: 'http://' + `namespace` + '/' `ID`  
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

## 4. Validate the Concept Scheme
1. The concept scheme URI must be 

## 




https://confluence.csiro.au/public/VOCAB/vocabulary-services/publishing-vocabularies/best-practice-in-formalizing-a-skos-vocabulary