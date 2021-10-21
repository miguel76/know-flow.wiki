The compositional primitives described in [Composing Flows](Composing-Flows) enable the specification of linear flows.
The following primitives provide a way to build more complex flows.

## Parallel

A _parallel_ flow allows to execute a set of flows on the same input.
The output of this flow is the sequence (represented as an array) of the outputs of each of the inner flows.
The flows may be executed in parallel (that is, no execution order is imposed).
The result sequence, anyway, respect the order of the flows.

![parallel](https://github.com/miguel76/know-flow/blob/main/wiki-images/parallel.png)

## For Each

The _for each_ flow provides a mechanism for iteration.
The inner flow is executed once for each element in the input sequence of bindings.
In each execution, the inner flow receives as input a sequence of length one, containing the current element.
Similarly to parallel, the output of the for each flow is the sequence of the outputs of each execution of the inner flow.
The order of execution of the instances of the inner flow is not defined, but, as for parallel, the result sequence respect the order of the input sequence.

![forEach](https://github.com/miguel76/know-flow/blob/main/wiki-images/forEach.png)