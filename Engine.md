The `FlowEngine` class (currently `TaskEngine` in the code) provides a way to execute flows.

In order to use it, you need to create an instance of `FlowEngine`, passing in the settings the actual SPARQL engine and its configuration.

```ts
let fe = new FlowEngine({
    engine: newComunicaEngine(),
    queryContext: {
        sources: [{ type: 'sparql', value: 'https://query.wikidata.org/sparql' }]
    }
});
```

Then flows can be executed using the method `run()`:

```ts
fe.run(someFlow)
```

The method `run()` returns a Promise. So the actual result needs to be retrieved through a callback:

```ts
fe.run(someFlow).then(data => {...}, err => {...});
```

In a async function, the `await` syntax may be used instead:

```ts
let flowResult = await fe.run(someFlow);
```

