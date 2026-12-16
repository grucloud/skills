# Keep continuations inside the pipeline (`rubico/no-pipe-chain`)

Add the next operation to the stage list and use `tryCatch` around the work that can fail.

## Formal patterns

**Bad**

```js
pipe(A, [B]).then(C);
```

**Good**

```js
pipe(A, [B, C]);
```

## Why this rule exists

### 1. Handle plain values and promises

A synchronous result may have no `then` or `catch` method. A single stage list handles both forms and removes the extra promise chain. Limit recovery to the operation whose failure the handler understands.

### 2. Inspect the pipeline

Check the length of the loaded text before parsing. If the breakpoint fires, the read completed and you can investigate the parser separately.

```js
pipe([
  readText,
  tap((text) => console.log("Characters read", text.length)),
  parseCSV,
]);
```

Set a breakpoint on the `console.log` line inside `tap`. Remove the tap after diagnosis.

## Real-world examples

**Bad**

```js
pipe(file, [readText]).then(parseCSV);
```

**Good**

```js
pipe(file, [readText, parseCSV]);
```

**Bad**

```js
pipe(order, [calculateTax]).then(renderReceipt);
```

**Good**

```js
pipe(order, [calculateTax, renderReceipt]);
```

**Bad**

```js
pipe(raw, [parseJSON]).catch(useDefaults);
```

**Good**

```js
pipe(raw, [tryCatch(parseJSON, useDefaults)]);
```
