*You can test these queries out against GSQ vocabs at https://vocabs.gsq.digital/sparql*

## 1. Concepts in a Concept Scheme

```
PREFIX skos:<http://www.w3.org/2004/02/skos/core#>
SELECT ?concept
WHERE {
	?concept a skos:Concept .
	?concept skos:inScheme <CONCEPT-SCHEME-URI> .
}
```

For example, for the Earth Science Data Category vocabulary with Concept Scheme URI of `<http://linked.data.gov.au/def/earth-science-data-category>`, the query is:

```
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
SELECT ?concept
WHERE {
	?concept a skos:Concept .
	?concept skos:inScheme <http://linked.data.gov.au/def/earth-science-data-category> .
}
```

* `PREFIX`: declarations of short form of namespaces, so you can type `skos:prefLabel` instead of `http://www.w3.org/2004/02/skos/core#prefLabel`
* `SELECT`: defining which variables in your query you want values returned. 
  * Like SQL you can list these individually or use an asterisk (*) to specify that you want values returned for all variables.
* `WHERE`: the graph pattern, with placeholders, used to match content in the target graph
  * in this example, the placeholder `?concept` will match all graph elements with type `skos:Concept` and that are in the scheme `<http://linked.data.gov.au/def/earth-science-data-category>`


## 2. Labels
Get all Concepts and their preferred labels (prefLabel) in a Concept Scheme
```
PREFIX skos:<http://www.w3.org/2004/02/skos/core#>
SELECT ?concept ?prefLabel 
WHERE {
  ?concept a skos:Concept .
  ?concept skos:prefLabel ?prefLabel .
  ?concept skos:inScheme <CONCEPT-SCHEME-URI> .
}
```
* here both the URI of the Concept (`?concept`) and it's preferred label (`?prefLabel`) are returned as both are matched in the `WHERE` clause and both are requested in the `SELECT` clause


## 3. Query compression
SPARQL `WHERE` clause matching statements can be compressed. Instead of writing (from above):

```
...
WHERE {
  ?concept a skos:Concept .
  ?concept skos:prefLabel ?prefLabel .
  ?concept skos:inScheme <CONCEPT-SCHEME-URI> .
}
```

You can write:

```
...
WHERE {
  ?concept a skos:Concept ;
           skos:prefLabel ?prefLabel ;
           skos:inScheme <CONCEPT-SCHEME-URI> .
}
```

Here the lines terminating with `;` carry the first part of the match over to the next line, so 

```
         skos:prefLabel ?prefLabel ;
```
inherits the `?concept` part to be effectively:

```
  ?concept skos:prefLabel ?prefLabel ;
```


## 4. Labels languages
Get all Concepts, Preferred Labels (prefLabel) and Descriptions in English language:

```
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
SELECT ?con ?pl ?def
WHERE {
  ?con a skos:Concept ;
       skos:prefLabel ?pl ;
       skos:definition ?def ;
       skos:inScheme <http://linked.data.gov.au/def/earth-science-data-category> .
  FILTER(LANG(?pl)="en" && LANG(?def)="en")
}
```


## 5. Top Concepts
Get all Top Concepts of a Concept Scheme where the preferred label is in English:

```
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
SELECT ?topConcept ?prefLabel
WHERE {
  <CONCEPT-SCHEME-URI> 
      skos:hasTopConcept ?topConcept .
  ?topConcept skos:prefLabel ?prefLabel .

  FILTER(LANG(?prefLabel) = "en")
}
```

* To further simplify the query, you can use short variable names. We've re-written the above query with short variable names below.

```
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
SELECT ?tc ?pl
WHERE {
  <CONCEPT-SCHEME-URI> 
      skos:hasTopConcept ?tc .
  ?tc skos:prefLabel ?pl .

  FILTER(LANG(?pl) = "en")
}
```


## 6. Narrower Concepts
Get all narrower concepts from a Broader Concept and order by Preferred Label.
It is not uncommon that the sets of results will return duplicates. If you don't want duplicates you can append `DISTINCT` after `SELECT`.
```
PREFIX skos:<http://www.w3.org/2004/02/skos/core#>
SELECT DISTINCT ?narrower ?narrower_pl 
WHERE {
  <CONCEPT-SCHEME-URI> 
      skos:narrower ?narrower .
  ?narrower skos:prefLabel ?narrower_pl .

  FILTER(LANG(?prefLabel) = "en")
}
ORDER BY ?pl
```

Alternatively, use **skos:broader**:
```
PREFIX skos:<http://www.w3.org/2004/02/skos/core#>
SELECT ?c ?p
WHERE {
   ?c a skos:Concept.
   ?c skos:prefLabel ?p.
   ?c skos:broader <http://linked.data.gov.au/def/geoadminfeatures/MapSeries>.
} order by ?p
```

## 7. Concepts within Collections
Get all the Concepts within the Collection with URI `<SOME-COLLECTION>`
```
PREFIX skos:<http://www.w3.org/2004/02/skos/core#>
SELECT ?con ?pl
WHERE {
  <SOME-COLLECTION> skos:member ?con .
  ?con skos:prefLabel ?pl .
}
ORDER BY ?pl
```


## 8. Get the top 2 levels of a vocab
To retrieve the top 2 levels (top concepts and the their immediate narrower terms) of the Earth Science Data Category vocabulary but not the 3+ level terms, use this:

```
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>

SELECT DISTINCT ?con ?pl ?b
WHERE {
  ?con a skos:Concept ;
       skos:prefLabel ?pl .

  { ?con skos:topConceptOf <http://linked.data.gov.au/def/earth-science-data-category> }  
  UNION
  { ?con skos:broader/skos:topConceptOf <http://linked.data.gov.au/def/earth-science-data-category> } 

  OPTIONAL { ?con skos:broader ?b }
}
ORDER BY ?pl
```

* `?con` is a `skos:Concept` and we retrieve it and its prefLabel
* we then further match only:
  * concepts (`?con`) that are top concepts of Earth Science Data Category
    * `?con skos:topConceptOf <http://linked.data.gov.au/def/earth-science-data-category>`
  * OR
  * concepts (`?con`) of Earth Science Data Category that have the top concepts as broader terms
    * `?con skos:broader/skos:topConceptOf <http://linked.data.gov.au/def/earth-science-data-category>`

The ***OR*** here is effected by the `UNION` keyword, `{ CLAUSE-1 } UNION { CLAUSE-2 }`

* the *path* `skos:broader/skos:topConceptOf` matches from a Concept to a Concept Scheme via a broader term, so you could write this out fully as:

```
?con skos:broader ?topConcept .
?topConcept skos:topConceptOf ?conceptScheme .
```

* Concepts 2 steps away from the ConceptScheme, e.g. `skos:broader/skos:broader/skos:topConceptOf` are not matched above

## 9. Using OPTIONAL to get concepts that have null values in variables

Some concepts have null values for variables like **altLabel**. If you don't wrap the query with `OPTIONAL`, then only the concepts that contain a value will return. See the use of `OPTIONAL` for both **?defintion** and **?altLabel** below.

````
PREFIX skos:<http://www.w3.org/2004/02/skos/core#>
SELECT ?concept ?prefLabel ?definition ?altLabel
WHERE {
  ?concept a skos:Concept .
  ?concept skos:prefLabel ?prefLabel .
  optional {?concept skos:definition ?definition} .
  optional {?concept skos:altLabel ?altLabel} .
  ?concept skos:inScheme <http://linked.data.gov.au/def/borehole-design> .
}
````

## 10. SPARQL Endpoint as Web Service
You can use the SPARQL endpoint as a web service simply by sending a HTTP POST request to the endpoint URL and provide the following parameters.  (URL-encoded):

* **query** - the SPARQL query string  
* **content-type** - specifies the result format  

For SELECT queries the available formats are:

* **text/xml** - rendered as XML, but returned as text
* **application/xml** - rendered and returned as XML
* **text/json** - rendered as JSON, but returned as text
* **application/json** - rendered and returned as JSON  
* **html/table**

### Here is the HTTP query before URL-encoding (carriage returns added for readability):
* Line 1 provides the endpoint `https://vocabs.gsq.digital/endpoint?query=`
* The last line states the format to render the results `&Accept=application/sparql-results+json`
```
https://vocabs.gsq.digital/endpoint?query=
PREFIX skos:<http://www.w3.org/2004/02/skos/core#>
select*where{?s a skos:Concept;skos:prefLabel ?pl;skos:inScheme <http://linked.data.gov.au/def/data-access-rights>;
FILTER(lang(?pl)="en").}
&Accept=application/sparql-results+json
```

### Here is the HTTP query with URL-encoding:
Copy and paste this into your browser to try it out.
```
https://vocabs.gsq.digital/endpoint?query=PREFIX%20skos%3A%3Chttp%3A%2F%2Fwww.w3.org%2F2004%2F02%2Fskos%2Fcore%23%3Eselect*where%7B%3Fs%20a%20skos%3AConcept%3Bskos%3AprefLabel%20%3Fpl%3Bskos%3AinScheme%20%3Chttp%3A%2F%2Flinked.data.gov.au%2Fdef%2Fdata-access-rights%3E%3BFILTER(lang(%3Fpl)%3D%22en%22).%7D&Accept=application/sparql-results%2Bjson
```

Note that VocPrez includes a query encoder option as well as a query test window (see https://vocabs.gsq.digital/sparql) so you can try out the queries in place and then encode them there for automated use.

## Reference
* SPARQL 1.1 Query Language https://www.w3.org/TR/sparql11-query  
* [Knowledge Graph queries with step-by-step examples](https://www.stardog.com/tutorials/sparql/)  
* [How To SPARQL](http://rdf.myexperiment.org/howtosparql)  
* [SPARQL Wikibooks](https://en.wikibooks.org/wiki/SPARQL)