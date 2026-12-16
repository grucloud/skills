# Write transformations in execution order (`rubico/no-nested-call-arrow`)

Replace a nested unary call with a pipeline of the same functions.

## Formal patterns

**Bad**

```js
(x) => B(A(x));
```

**Good**

```js
pipe([A, B]);
```

## Why this rule exists

### 1. Remove the outer arrow and nested calls

To follow `B(A(x))`, the reader starts in the middle and works outward. `pipe([A, B])` lists each operation once in execution order. If `A` returns a promise, the pipeline waits before passing its result to `B`.

### 2. Inspect the pipeline

Inspect the parsed configuration before validation. A missing key here narrows the problem to the input or parser.

```js
pipe([
  parseJSON,
  tap((config) =>
    console.log("Configuration keys", Object.keys(config))
  ),
  validateConfig,
]);
```

Set a breakpoint on the `console.log` line inside `tap`. Remove the tap after diagnosis.

## Real-world examples

**Bad**

```js
(x) => validateConfig(parseJSON(x));
```

**Good**

```js
pipe([parseJSON, validateConfig]);
```

**Bad**

```js
(x) => calculateTotal(loadCart(x));
```

**Good**

```js
pipe([loadCart, calculateTotal]);
```

**Bad**

```js
(x) => extractEvents(decodePayload(x));
```

**Good**

```js
pipe([decodePayload, extractEvents]);
```
