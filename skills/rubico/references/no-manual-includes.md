# Configure a membership test once (`rubico/no-manual-includes`)

Use `isIn` with an array or Set of accepted values.

## Formal patterns

**Bad**

```js
(x) => [A, B].includes(x);
```

**Good**

```js
isIn([A, B]);
```

## Why this rule exists

### 1. Separate fixed choices from each item

An inline array literal inside the arrow is rebuilt for each call. Configuring the predicate once removes the wrapper and lets several callers share the same choices. A string container would allow substring matches.

### 2. Inspect the pipeline

Inspect the HTTP method before the test. Check for unexpected casing or whitespace when a valid method is rejected.

```js
pipe([
  get("method"),
  tap((method) => console.log("HTTP method", method)),
  isIn(["GET", "HEAD"]),
]);
```

Set a breakpoint on the `console.log` line inside `tap`. Remove the tap after diagnosis.

## Real-world examples

**Bad**

```js
(x) => ["GET", "HEAD"].includes(x);
```

**Good**

```js
isIn(["GET", "HEAD"]);
```

**Bad**

```js
(x) => [200, 204].includes(x);
```

**Good**

```js
isIn([200, 204]);
```

**Bad**

```js
(x) => ["paid", "settled"].includes(x);
```

**Good**

```js
isIn(["paid", "settled"]);
```
