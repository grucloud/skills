# Call a method on the current value (`rubico/no-method-wrapper`)

Configure `callProp` with the method name and any fixed arguments.

## Formal patterns

**Bad**

```js
(x) => x.A(B);
```

**Good**

```js
callProp("A", B);
```

## Why this rule exists

### 1. Remove a repeated receiver

The arrow in `x => x.slice(1)` exists only to name the receiver. `callProp("slice", 1)` keeps the receiver implicit and calls its method with the correct `this`. Use a separate stage when the arguments depend on the current input.

### 2. Inspect the pipeline

Inspect the remaining rows after removing a header. If the first data row is missing, check the original array before slicing.

```js
pipe([
  callProp("slice", 1),
  tap((rows) => console.log("First data row", rows[0])),
  map(parseRow),
]);
```

Set a breakpoint on the `console.log` line inside `tap`. Remove the tap after diagnosis.

## Real-world examples

**Bad**

```js
(x) => x.slice(1);
```

**Good**

```js
callProp("slice", 1);
```

**Bad**

```js
(x) => x.split("/");
```

**Good**

```js
callProp("split", "/");
```

**Bad**

```js
(x) => x.endsWith(".json");
```

**Good**

```js
callProp("endsWith", ".json");
```
