
## Get all concepts in a concept scheme
```
PREFIX skos:<http://www.w3.org/2004/02/skos/core#>
SELECT ?subject 
WHERE {
  ?subject a skos:Concept;
  skos:inScheme<http://linked.data.gov.au/def/earth-science-data-category/conceptScheme>;.
}
```
* The first part of a query is the declaration of one or more prefixes. Prefixes are not required, they just save rewriting the namespace each time you use it in a query and it makes the query easier to read.  
* The second part of a query is SELECT, defining which variables in your query you want values returned for. Like SQL you can list these individually or use an asterisk (*) to specify that you want values returned for all variables.
* The third part is a WHERE clause that is used to extract only those records that fulfil the specified conditions.

## Get all concepts (subjects) and their preferred label (prefLabel) in a concept scheme
```
PREFIX skos:<http://www.w3.org/2004/02/skos/core#>
SELECT ?subject ?prefLabel 
WHERE {
  ?subject a skos:Concept.
  ?subject skos:prefLabel ?prefLabel.
  ?subject skos:inScheme<http://linked.data.gov.au/def/earth-science-data-category/conceptScheme>.
}
```

* NOTE: There is a difference between a semi-colon (;) and a full-stop (.) at the end of each line in the WHERE clause.  
* Each line is a _triple_ made up of a _subject_, a _predicate_ and an _object_.  
* In the above query `?subject a skos:Concept;` means WHERE the `subject` `a` (is a type of) `skos concept`.  
* A semi-colon (;) rather than a full-stop (.) can be used after each triple to replace the subject for the next triple if it is the same, leaving you only needing to define the predicate and object. This improves readability.
* So, an easier way to write the above query is:

```
PREFIX skos:<http://www.w3.org/2004/02/skos/core#>
SELECT ?subject ?prefLabel 
WHERE {
  ?subject a skos:Concept;
  skos:prefLabel ?prefLabel;
  skos:inScheme<http://linked.data.gov.au/def/earth-science-data-category/conceptScheme>.
}
```

## Get all concepts, preferred label and description in English language
```
PREFIX skos:<http://www.w3.org/2004/02/skos/core#>
SELECT * 
WHERE {
  ?subject a skos:Concept;
  skos:prefLabel ?prefLabel;
  skos:definition ?definition;
  skos:inScheme<http://linked.data.gov.au/def/earth-science-data-category/conceptScheme>.
  FILTER(lang(?prefLabel)="en" && lang(?definition)="en").
}
```

## Get all top concepts of a concept scheme
```
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
SELECT ?topConcept ?prefLabel
WHERE {
  <http://linked.data.gov.au/def/earth-science-data-category/conceptScheme> skos:hasTopConcept ?topConcept.
  ?topConcept skos:prefLabel ?prefLabel.
  FILTER(lang(?prefLabel) = "en")
}
```

* To further simplify the query, you can use short variable names. We've re-written the above query with short variable names below.
```
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
SELECT ?tc ?pl
WHERE {
  <http://linked.data.gov.au/def/earth-science-data-category/conceptScheme> skos:hasTopConcept ?tc.
  ?tc skos:prefLabel ?pl.
  FILTER(lang(?pl) = "en")
}
```

## Get all narrower concepts in a broader concept and order by preferred label
It is not uncommon that the sets of results will return duplicates. If you don't want duplicates you can append DISTINCT after SELECT.
```
PREFIX skos:<http://www.w3.org/2004/02/skos/core#>
SELECT DISTINCT ?narrower ?prefLabel 
WHERE {
  <http://linked.data.gov.au/def/earth-science-data-category/geophysics> skos:narrower ?narrower.
  ?narrower skos:prefLabel ?prefLabel.
  FILTER(lang(?prefLabel) = "en")
}
ORDER BY ?prefLabel
```


## Reference
* SPARQL 1.1 Query Language https://www.w3.org/TR/sparql11-query  
* [How To SPARQL](http://rdf.myexperiment.org/howtosparql)