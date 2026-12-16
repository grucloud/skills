# Separate the decision from the branches (`rubico/no-ternary`)

Use `switchCase` with a predicate and two stages for the possible outcomes.

## Formal patterns

**Bad**

```js
(x) => (A(x) ? B(x) : C(x));
```

**Good**

```js
switchCase([A, B, C]);
```

## Why this rule exists

### 1. Give each branch a small function

A ternary often repeats the same argument in the condition and both branches. Passing the three functions directly removes the forwarding arrow and lets each branch be tested on its own. A pending promise is truthy in a ternary. `switchCase` waits for the decision.

### 2. Inspect the pipeline

Put the breakpoint inside the member branch. It should fire only for members, before the discount is calculated.

```js
switchCase([
  isMember,
  pipe([
    tap((order) => console.log("Member order", order.id)),
    memberPrice,
  ]),
  listPrice,
]);
```

Set a breakpoint on the `console.log` line inside `tap`. Remove the tap after diagnosis.

## Real-world examples

**Bad**

```js
(x) => (isCached(x) ? readCache(x) : loadPage(x));
```

**Good**

```js
switchCase([isCached, readCache, loadPage]);
```

**Bad**

```js
(x) => (isMember(x) ? memberPrice(x) : listPrice(x));
```

**Good**

```js
switchCase([isMember, memberPrice, listPrice]);
```

**Bad**

```js
(name) => (isBlank(name) ? "Guest" : name);
```

**Good**

```js
switchCase([isBlank, () => "Guest", identity]);
```
