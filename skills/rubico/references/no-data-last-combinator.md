# Start from the input (`rubico/no-data-last-combinator`)

Pass available data to `pipe` and list the configured operations in execution order.

## Formal patterns

**Bad**

```js
filter(f)(x);
```

**Good**

```js
pipe(x, [filter(f)]);
```

## Why this rule exists

### 1. Keep the entry point visible

In `filter(f)(x)` the reader reaches the input only after reading the predicate. With `pipe(x, [filter(f)])` the next operation can be added to the same list without wrapping the previous expression. Use `pipe([source, consume])()` when the source takes no input.

### 2. Inspect the pipeline

Inspect the incoming tickets before filtering. Move the tap after the filter to compare how many remain.

```js
pipe(tickets, [
  tap((items) => console.log("Incoming tickets", items.length)),
  filter(isOpen),
]);
```

Set a breakpoint on the `console.log` line inside `tap`. Remove the tap after diagnosis.

## Real-world examples

**Bad**

```js
map(renderCard)(products);
```

**Good**

```js
pipe(products, [map(renderCard)]);
```

**Bad**

```js
filter(isOpen)(tickets);
```

**Good**

```js
pipe(tickets, [filter(isOpen)]);
```

**Bad**

```js
pipe([decode, validate])(packet);
```

**Good**

```js
pipe(packet, [decode, validate]);
```
