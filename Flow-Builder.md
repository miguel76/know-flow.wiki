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
fb.op_1(params_1)... .op_n(params_n).next(subflow).apply(fun_1)... .apply(fun_n)
```

Where ```ts op_1... op_n```

**TODO**: add description of commands