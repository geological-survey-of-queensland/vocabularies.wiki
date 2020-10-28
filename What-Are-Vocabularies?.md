Vocabularies are a set of defined and related terms, known as Concepts.

Vocabularies are stored in a format known as Resource Description Framework (RDF), typically as a .ttl file.

Vocabularies have a _Concept Scheme_ that defines what is in the vocabulary and its context.

Each concept within a vocabulary must fit within the overall Concept Scheme.

Where a vocabulary is hierarchical, each concept must logically be included in any broader parent concept it may have.

Vocabularies are an evolution of traditional Code Lists and Keyword Lists, but differ in some key ways.
* Vocabulary content should be determined, or at least reviewed, by experts and carefully added. Keyword lists are commonly populated with terms from end-users.
* Vocabularies are controlled lists strictly governed to ensure they describe what they are intended to. Keyword lists more closely resemble natural language but are more prone to scope creep and conflation of multiple attributes.
* Vocabularies have the ability to support hierarchical structures. A search for any term will bring back results for that term and all its subsidiaries.
* Vocabularies allow for multiple aliases to a single concept. A search on Aluminum can still return all the results tagged as Aluminium. In a flat code list each alias used has to be entered as its own term.
* Vocabularies designed to be read by both Machines and Humans 
