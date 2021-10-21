Data operations allow to manipulate the current sequence of bindings, possibly accessing the RDF dataset in the process.

The operations are based on operators of the SPARQL algebra like `Filter` and `Join`. Furthermore, shortcut for useful combinations of operations are given.

The operators are applied on the input sequence of bindings and possibly other given parameters.
For example `Filter` is defined in the SPARQL algebra as a function `Filter(E,P)`, where `E` is an expression and `P` is a pattern.

