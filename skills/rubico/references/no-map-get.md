# Project one field with pluck (`rubico/no-map-get`)

Use `pluck` when every item contributes the same field path.

## Formal patterns

**Bad**

```js
map(get("A"));
```

**Good**

```js
pluck("A");
```

## Why this rule exists

### 1. Name the output directly

The path is the only configuration needed for this transformation. `pluck("sku")` removes a nested getter and tells the reader to expect a collection of SKU values. Keep `map` when each selected value also needs processing.

### 2. Inspect the pipeline

Inspect the first projected SKU before indexing. If it is missing, move the tap before the projection and examine the first product.

```js
pipe([
  pluck("sku"),
  tap((skus) => console.log("First SKU", skus[0])),
  buildIndex,
]);
```

Set a breakpoint on the `console.log` line inside `tap`. Remove the tap after diagnosis.

## Real-world examples

**Bad**

```js
map(get("sku"));
```

**Good**

```js
pluck("sku");
```

**Bad**

```js
map(get("customer.id"));
```

**Good**

```js
pluck("customer.id");
```

**Bad**

```js
map(get("createdAt"));
```

**Good**

```js
pluck("createdAt");
```
