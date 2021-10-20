The context of execution of a flow is two-fold:
* an RDF dataset;
* a sequence of bindings.

In the bindings, the variable `?_` is considered the default variable.
Many know-flow operations provide shortcuts to deal with the default variable.
That simplify many common query patterns.

The first part of the context of execution, the RDF dataset, is shared by all the operations in a flow.
The second part instead, the sequence of bindings, is modified by the operations.

When a sequence of bindings is not given as input of a flow, it fallback to the default sequence.
The default sequence of bindings is composed of a single binding with no bound variables (which inside a SPARQL query would be `VALUES () {()}`). 

