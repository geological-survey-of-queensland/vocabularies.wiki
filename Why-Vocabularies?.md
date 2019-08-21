If data is the currency of trade for GSQ, then that data must be:
* Discoverable
* Accessible
* Of a known quality
* Usable
* Managed at a sustainable cost

To achieve these five objectives, GSQ launched the Geoscience Data Modernisation Project (GDMP). GDMP's goal is to unlock the full value of geoscience data to enable industry success. 

GDMP is transforming GSQ from the _as-is_ to the _to-be_ state.

|As is|To Be|
|--|--|
|Variety of geoscience subjects|Standard representation of concepts|
|Restrictive database reference tables|Universally available lookups|
|Heterogeneous data structures|Linked data structures – standards based|
|Diverse terminology|Controlled vocabularies|
|Database primary keys|Universally unique persistent identifiers|
|Data trust issues|Data provenance recorded|
|Multiple metadata repositories|One metadata repository|
|Designed for humans|Designed for humans and computers|

## Data Catalogue

One of the key components that GDMP is implementing is a **data catalogue**: _A single catalogue of all data – digital, physical, federated._

![GSQ Vocabulary Context](https://github.com/geological-survey-of-queensland/vocabularies/blob/master/gsq-data-catalogue-concept.png)

The four components of the data catalogue are:
1. **Standardised data schemas** (data profiles) - agreed models of data classes, their attributes, and relationships.
2. **Controlled vocabularies** - agreed sets of terms to enable data to be shared and reused across application, enterprise, and community boundaries.
3. **Persistent identifiers** - a long-lasting reference to a digital resource such as a document, file, web page, or other object.
4. **Linked data** - connecting related data so that a person or machine can explore the web of data.  With linked data, when you have some of it, you can find other, related, data.

## Understanding vocabularies
Q. Why do we need a vocabulary?  
A. To enable information discovery & exchange for both human and machine.

### What have vocabularies ever done for me?

* Vocabularies provide a common way to talk about things, their properties, inter-relationships, and categories
* Vocabularies cater for preferred and variant terms
* Vocabularies remove ambiguity through notes and descriptions
* Vocabularies allow data to be linked to and/or merged with other data by referencing common terms

### How to we create vocabularies?
1. Talk to the GSQ Geoscience Information team. They will be able to help and guide.
1. Look for international or national vocabularies at such places as:  
    a. Research Vocabularies Australia https://vocabs.ands.org.au/  
    a. Geoscience Australia http://ldweb.ga.gov.au/def/voc/ga/  
    a. ISO 19115 https://geo-ide.noaa.gov/wiki/index.php?title=ISO_19115_and_19115-2_CodeList_Dictionaries  
    a. Basel Register https://bartoc.org/  
1. Harvest from lookup lists from existing systems (e.g. MERLIN, GEM)
1. Use the [SKOS](https://www.w3.org/TR/2009/REC-skos-reference-20090818/) notation to create the vocabulary
1. Save the vocabulary in the [Turtle (TTL) syntax](https://en.wikipedia.org/wiki/Turtle_(syntax))
1. Publish the vocabulary - see the [home page](https://github.com/geological-survey-of-queensland/vocabularies) of this vocabulary repository for instructions

## See also

**DCAT** increases the discoverability of datasets by describing datasets in a catalog using a standard model and vocabulary https://w3c.github.io/dxwg/dcat/

**SKOS Core Guide** https://www.w3.org/TR/2005/WD-swbp-skos-core-guide-20051102/

**SKOS Reference** https://www.w3.org/TR/2009/REC-skos-reference-20090818/