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

An extra arrow gives the reader another call to check and the debugger another frame to step through. Keep a wrapper when it binds a receiver, discards arguments or adapts a callback signature.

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
(row) => row;
```

**Good**

```js
identity;
```
