know-flow provides a way to query a data source modelled as one or multiple graphs.
The expected data model is RDF, albeit potentially any data source can be queried as long as is mapped RDF.

In RDF data are organized around resources.
Relations between resources are represented through triples, i.e. subject-predicate-object associations.
The subject and object is a pair of related resources. The predicate is another resource which specify the meaning of the relation.
Resources used in the predicate role are called properties.
Furthermore, the object of a triple can be a literal, i.e. a simple value conforming to some basic datatype as string, integer, date, etc.

Resources and datatypes in RDF are represented as IRIs (Internationalized Resource Identifiers) which is an extension of web URLs to uniquely identify concepts.
To reduce the complexity of memorizing and writing down long IRIs, RDF provide a shortening mechanism with which to the initial part of an IRI can be associated an abbreviation. Usually IRIs and prefixes are used so that a group of related concepts can be written using the same prefix.

An RDF graph is simply defined as set of triples.
An RDF dataset is a set of graphs, all of which but one are named with an IRI. The unnamed graph is called the default graph and is the one targeted by queries and operations if no named graph is explicitly selected. 
All the know-flow operations assume an underlying RDF Dataset as input.


