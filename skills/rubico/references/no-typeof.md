# Use a named type predicate (`rubico/no-typeof`)

Use an existing predicate such as `isString` or `isFunction` when its accepted values match the intended contract.

## Formal patterns

**Bad**

```js
(x) => typeof x === "string";
```

**Good**

```js
isString;
```

## Why this rule exists

### 1. Keep type checks reusable

A named predicate removes the parameter, comparison and repeated type string from each callback. Verify the accepted domain first. Rubico `isString` also accepts boxed strings, while the primitive `typeof` check excludes them.

### 2. Inspect the pipeline

Inspect the selected label before testing its type. A missing field and a numeric label both fail the predicate but require different fixes.

```js
pipe([
  get("label"),
  tap((label) => console.log("Selected label", label)),
  isString,
]);
```

Set a breakpoint on the `console.log` line inside `tap`. Remove the tap after diagnosis.

## Real-world examples

**Bad**

```js
(value) => typeof value === "string";
```

**Good**

```js
isString;
```

**Bad**

```js
(handler) => typeof handler === "function";
```

**Good**

```js
isFunction;
```

**Bad**

```js
(row) => typeof row.label === "string";
```

**Good**

```js
pipe([get("label"), isString]);
```
