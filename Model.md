The flow model is described recursively below in haskell-like syntax.

```haskell
data Flow = Action function
          | Operation Op Flow
          | Cascade Flow function
          | ForEach Flow
          | Parallel Flow Flow ... Flow
data Op = Join rightPattern | Filter expression | ...
```

A `Flow` (aka `Task` in the code) is built from five primitives:
* `Action`: any function to be executed, with the current sequence of bindings as input;
* `Operation` (aka `QueryAndTask` in the code): any SPARQL operation to be executed, with the current sequence of bindings as one of its inputs, followed by further primitives;
* `Cascade`: any flow, with a function executed after it, with output of the inner flow as input;
* `ForEach`: the repeated execution of a flow, once for each binding in the input sequence;
* `Parallel`: the parallel execution of a sequence of flows.

`Op` is any SPARQL operator plus parameters and one of its inputs if binary (e.g., Join). 

Note: `Action` primitive could be dropped (at least formally) if `Op` includes identity operator (in that case, it would be just a special case of `Cascade`.