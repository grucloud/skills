# Negate the predicate directly (`rubico/no-inline-negation`)

Pass a predicate to `not` instead of writing an arrow that calls it and negates the result.

## Formal patterns

**Bad**

```js
(x) => !A(x);
```

**Good**

```js
not(A);
```

## Why this rule exists

### 1. Negate the resolved decision

A promise is truthy even when it will resolve to false. Applying `!` to that promise immediately yields false. `not(hasPermission)` waits for the decision and removes the parameter and forwarding call.

### 2. Inspect the pipeline

Inspect the permission decision before inversion. A false decision should become true after `not`.

```js
not(
  pipe([
    hasPermission,
    tap((allowed) => console.log("Permission granted", allowed)),
  ])
);
```

Set a breakpoint on the `console.log` line inside `tap`. Remove the tap after diagnosis.

## Real-world examples

**Bad**

```js
(x) => !isEnabled(x);
```

**Good**

```js
not(isEnabled);
```

**Bad**

```js
(x) => !hasPermission(x);
```

**Good**

```js
not(hasPermission);
```

**Bad**

```js
() => !maintenance;
```

**Good**

```js
not(() => maintenance);
```
