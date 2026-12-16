# Make a dynamic lookup a stage (`rubico/no-dynamic-bracket-lookup`)

Use `get([key])` for a variable property name. Keep the key in scope when it varies per call.

## Formal patterns

**Bad**

```js
(x) => x[A];
```

**Good**

```js
get([A]);
```

## Why this rule exists

### 1. State which input changes

A configured getter removes the arrow that repeats the record argument. The single-element path also treats a key such as `"price.usd"` as one property. When the key changes and the table stays fixed, use `code => pipe(labels, [get([code])])`.

### 2. Inspect the pipeline

Inspect the requested column and its value together. If the result is missing, check whether the table uses a literal dotted key or a nested path.

```js
pipe([
  get([column]),
  tap((value) => console.log("Selected column", column, value)),
  formatCell,
]);
```

Set a breakpoint on the `console.log` line inside `tap`. Remove the tap after diagnosis.

## Real-world examples

**Bad**

```js
(x) => x[locale];
```

**Good**

```js
get([locale]);
```

**Bad**

```js
(x) => x[column];
```

**Good**

```js
get([column]);
```

**Bad**

```js
(code) => labels[code];
```

**Good**

```js
(code) => pipe(labels, [get([code])]);
```
