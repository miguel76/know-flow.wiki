The context of execution of a flow is two-fold:
* an RDF dataset;
* a sequence of bindings.

In the bindings, the variable `?_` is considered the default variable.
Many know-flow operations provide shortcuts to deal with the default variable.
That simplify many common query patterns.

The first part of the context of execution, the RDF dataset, is shared by all the operations in a flow.
The second part instead, the sequence of bindings, is modified by the operations.

When no input sequence of bindings is given, it falls back to the default, i.e. a single binding with no bound variables (which in a SPARQL query would be `VALUES () {()}`). 

