# Pass the function directly (`rubico/no-passthrough-wrapper`)

Use the existing function as a stage when an arrow only forwards its argument. Use `identity` when it only returns its input.

## Formal patterns

**Bad**

```js
(x) => A(x);
```

**Good**

```js
A;
```

## Why this rule exists

### 1. Remove a function that does no work

An extra arrow gives the reader another call to check and the debugger another frame to step through. Keep a wrapper when it binds a receiver, discards arguments or adapts a callback signature.

### 2. Inspect the pipeline

Inspect the amount before formatting. Add the tap beside the formatter so the formatter remains reusable and the log can be removed independently.

```js
pipe([
  get("price"),
  tap((amount) => console.log("Unformatted price", amount)),
  formatPrice,
]);
```

Set a breakpoint on the `console.log` line inside `tap`. Remove the tap after diagnosis.

## Real-world examples

**Bad**

```js
(x) => formatPrice(x);
```

**Good**

```js
formatPrice;
```

**Bad**

```js
(x) => parseHeader(x);
```

**Good**

```js
parseHeader;
```

**Bad**

```js
(row) => row;
```

**Good**

```js
identity;
```
