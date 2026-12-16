# Combine compatible collection stages (`rubico/no-consecutive-collection-stages`)

Combine adjacent operations only when the callbacks are pure, unary and independent of traversal order.

## Formal patterns

**Bad**

```js
pipe([map(A), map(B)]);
```

**Good**

```js
pipe([map(pipe([A, B]))]);
```

## Why this rule exists

### 1. Avoid unnecessary intermediate collections

Two maps build a whole intermediate array. One map with a small pipeline describes the work for each item. Combining stages can change callback order and short-circuit work. Keep `map` followed by `filter` separate when the result must contain transformed items.

### 2. Inspect the pipeline

Inspect one parsed row at a time inside the mapper. To inspect the entire parsed batch, keep two maps and put the tap between them.

```js
map(
  pipe([
    parseRow,
    tap((row) => console.log("Parsed row", row.id)),
    normalizeRow,
  ])
);
```

Set a breakpoint on the `console.log` line inside `tap`. Remove the tap after diagnosis.

## Real-world examples

**Bad**

```js
pipe([map(parseRow), map(normalizeRow)]);
```

**Good**

```js
pipe([map(pipe([parseRow, normalizeRow]))]);
```

**Bad**

```js
pipe([filter(isPaid), filter(isLate)]);
```

**Good**

```js
pipe([filter(and([isPaid, isLate]))]);
```

**Bad**

```js
pipe([map(balanceOf), some(isNegative)]);
```

**Good**

```js
pipe([some(pipe([balanceOf, isNegative]))]);
```
