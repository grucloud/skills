# Carry results through the pipeline (`rubico/no-mutable-binding`)

Use `const` for a stable binding. When a value changes through successive operations, compose those operations.

## Formal patterns

**Bad**

```js
let A = B;
```

**Good**

```js
const A = B;
```

## Why this rule exists

### 1. Remove assignments that only pass values forward

Reusing `total` for the subtotal and final amount forces the reader to track its meaning line by line. `pipe(cart, [subtotal, addTax])` makes the order explicit without naming either intermediate result. Declaring an object with `const` still allows its properties to change.

### 2. Inspect the pipeline

Inspect the subtotal before tax. The log can be removed without changing an assignment or adding a return statement.

```js
pipe(cart, [
  subtotal,
  tap((amount) => console.log("Before tax", amount)),
  addTax,
]);
```

Set a breakpoint on the `console.log` line inside `tap`. Remove the tap after diagnosis.

## Real-world examples

**Bad**

```js
let limit = 100;
```

**Good**

```js
const limit = 100;
```

**Bad**

```js
var retries = 3;
```

**Good**

```js
const retries = 3;
```

**Bad**

```js
let total = subtotal(cart);
total = addTax(total);
```

**Good**

```js
const total = pipe(cart, [subtotal, addTax]);
```
