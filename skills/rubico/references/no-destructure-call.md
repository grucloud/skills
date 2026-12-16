# Select a field before calling its consumer (`rubico/no-destructure-call`)

Use `get` to select the input and pass the consumer directly as the next stage.

## Formal patterns

**Bad**

```js
({ A }) => B(A);
```

**Good**

```js
pipe([get("A"), B]);
```

## Why this rule exists

### 1. Remove the forwarding arrow

Destructuring binds a field only to repeat its name in the call. A getter states the path once and leaves the consumer independent of the record shape. Check missing fields because `get` can return `undefined` where nested property access would throw.

### 2. Inspect the pipeline

Check the selected items before computing a subtotal. An absent array points to a selection or input problem.

```js
pipe([
  get("items"),
  tap((items) => console.log("Item count", items?.length)),
  subtotal,
]);
```

Set a breakpoint on the `console.log` line inside `tap`. Remove the tap after diagnosis.

## Real-world examples

**Bad**

```js
({ email }) => normalizeEmail(email);
```

**Good**

```js
pipe([get("email"), normalizeEmail]);
```

**Bad**

```js
({ items }) => subtotal(items);
```

**Good**

```js
pipe([get("items"), subtotal]);
```

**Bad**

```js
({ request }) => parseURL(request.url);
```

**Good**

```js
pipe([get("request.url"), parseURL]);
```
