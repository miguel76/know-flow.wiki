Flows are built on top of each other, composing them through a set of predefined primitives.

**TODO**: add basic compositional primitives

## Action

The simplest flow is a single _action_.
An action take as input a sequence of bindings and perform a user defined function,
which may or not return an output
and may or not have side effects.
It does not access the RDF dataset.

![action](https://github.com/miguel76/know-flow/blob/main/wiki-images/action.png)

## Data Operation

A _data operation_ is a flow that perform some data handling (filtering some values, traversing a graph, etc.)
that create a new sequence of bindings, passed then to another flow.
It may access the RDF dataset. There is a predefined set of available operations.

![data operation](https://github.com/miguel76/know-flow/blob/main/wiki-images/dataOp.png)

![cascade](https://github.com/miguel76/know-flow/blob/main/wiki-images/cascade.png)