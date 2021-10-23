The FlowBuilder class (currently TaskBuilder in the code) provides a fluent interface for building flows.

In order to use the interface, you need to create an instance of FlowBuilder, optionally passing to the constructor some settings to be used when parsing SPARQL fragments from text and building RDF objects.

```ts
const fb =  new FlowBuilder({
    prefixes: {
        'rdf': 'http://www.w3.org/1999/02/22-rdf-syntax-ns#',
        'rdfs': 'http://www.w3.org/2000/01/rdf-schema#',
        'wd': 'http://www.wikidata.org/entity/',
        'wdt': 'http://www.wikidata.org/prop/direct/'
    }
});
```

The syntax to build a complete flow is the following one

```ts
fb.op_1(params_1)... .op_n(params_n).next(subflows).apply(fun_1)... .apply(fun_n)
```

where
* `op_1`... `op_n` are among a set of commands to create specific data operations (e.g., `.filter(expr)` creates `Filter(expr, *)`);
* `.op_1(params_1)`... `.op_n(params_n)` add a (possibly empty) sequence of data operations;
* `.next(subflows)` (optional) passes the data to existing flow(s);
* `.apply(fun_1)`... `.apply(fun_n)` add the cascade call of a (possibly empty) sequence of developer-defined functions.

Every part is optional, but to have a complete flow at least the `next` or one `apply` must be used.
Otherwise, the result is a \emph{dangling flow} that can be later completed by adding one those commands.
Dangling flows can be useful to avoid redundancy when multiple flows have the initial part in common.

