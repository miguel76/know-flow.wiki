Flows are built on top of each other, composing them through a set of predefined primitives.

## Action

The simplest flow is a single _action_.
An action take as input a sequence of bindings and perform a user defined function,
which may or not return an output
and may or not have side effects.
It does not access the RDF dataset.

![action](https://github.com/miguel76/know-flow/blob/main/wiki-images/action.png)

## Data Operation

A _data operation_ is a flow that perform some data handling (filtering some values, traversing a graph, etc.)
that create a new sequence of bindings, passed on to another flow.
It may access the RDF dataset. There is a predefined set of available operations.
Data operations do not have side effects.

![data operation](https://github.com/miguel76/know-flow/blob/main/wiki-images/dataOp.png)

## Cascade

The _cascade_ flow is meant to combine an existing flow with a new action to be performed after it.
The action takes a input the output of the inner flow and may return a new output.
As the data operation allows any number of operations on data at the beginning of a flow,
the cascade  allows any number of actions at the end.

![cascade](https://github.com/miguel76/know-flow/blob/main/wiki-images/cascade.png)