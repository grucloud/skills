# Compose boolean predicates (`rubico/no-logical-operators`)

Use `and` and `or` when combining tests on the same input.

## Formal patterns

**Bad**

```js
(x) => A(x) && B(x);
```

**Good**

```js
and([A, B]);
```

## Why this rule exists

### 1. State the tests once

Repeating the argument in every call obscures which predicates participate. `and([isActive, isVerified])` names each test once and handles promise results. JavaScript logical operators can also select values. Use a separate value-selection expression when the caller needs an operand.

### 2. Inspect the pipeline

Observe the first test inside the combination. An inactive account should fail the combined check regardless of its verification status.

```js
and([
  pipe([
    isActive,
    tap((active) => console.log("Active account", active)),
  ]),
  isVerified,
]);
```

Set a breakpoint on the `console.log` line inside `tap`. Remove the tap after diagnosis.

## Real-world examples

**Bad**

```js
(x) => isActive(x) && isVerified(x);
```

**Good**

```js
and([isActive, isVerified]);
```

**Bad**

```js
(x) => hasStock(x) && isDiscounted(x);
```

**Good**

```js
and([hasStock, isDiscounted]);
```

**Bad**

```js
(user) => isOwner(user) || isAdmin(user);
```

**Good**

```js
or([isOwner, isAdmin]);
```
