Data operations allow to manipulate the current sequence of bindings, possibly accessing the RDF dataset in the process.

The operations are based on operators of the SPARQL algebra like `Filter` and `Join`. Furthermore, shortcuts for useful combinations of operations are given.

The operators are applied on the input sequence of bindings and possibly other given parameters.

For example, `Filter` is defined in the SPARQL algebra as a construct `Filter(E, P)`, where `E` is an expression and `P` is a pattern.
During execution, a pattern returns a sequence of bindings.
In know-flow, the corresponding operation is `Filter(E, *)`, where `*` is a placeholder for the input sequence of binding and `E` is an expression passed as parameter when building the flow.

![filter operation](https://github.com/miguel76/know-flow/blob/main/wiki-images/filterOp.png)

The following operations are currently supported:
* `Filter(E, *)` filters the input sequence of bindings, keeping the items for which the expression `E` is true;
* `Join(*, P)` joins the input sequence of bindings with the sequence of bindings given by the evaluation of `P` over the given RDF dataset;
* `Rename(oldVarname, newVarname, *)` renames the variable `oldVarname` as `newVarname`.

Note that `Rename` is not a SPARQL algebra operator, but it is useful for our purposes.

Support for further operations is on the way.

