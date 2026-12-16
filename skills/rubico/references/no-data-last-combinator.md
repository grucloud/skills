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

In `filter(f)(x)` the reader reaches the input only after reading the predicate. With `pipe(x, [filter(f)])` the next operation can be added to the same list without wrapping the previous expression. Use `pipe([source, consume])()` when the source takes no input.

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
pipe([decode, validate])(packet);
```

**Good**

```js
pipe(packet, [decode, validate]);
```
