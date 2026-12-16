# Return the composed pipeline directly (`rubico/no-redundant-pipe-forward`)

Use `pipe([A, B])` when the outer arrow only forwards its input into `pipe`.

## Formal patterns

**Bad**

```js
(x) => pipe(x, [A, B]);
```

**Good**

```js
pipe([A, B]);
```

## Why this rule exists

### 1. Remove a redundant call

The forwarding arrow names the same input twice and builds the pipeline on every call. Defining the pipeline once gives callers a reusable function. Keep an outer scope when later stages capture the original input or when a wrapper deliberately restricts arguments.

### 2. Inspect the pipeline

Inspect the decoded message before dispatch. A breakpoint here shows the exact object the dispatcher receives without adding a wrapper.

```js
pipe([
  decodeMessage,
  tap((message) => console.log("Message type", message.type)),
  dispatch,
]);
```

Set a breakpoint on the `console.log` line inside `tap`. Remove the tap after diagnosis.

## Real-world examples

**Bad**

```js
(x) => pipe(x, [parseDate, formatDay]);
```

**Good**

```js
pipe([parseDate, formatDay]);
```

**Bad**

```js
(x) => pipe(x, [loadAccount, listOrders]);
```

**Good**

```js
pipe([loadAccount, listOrders]);
```

**Bad**

```js
(x) => pipe(x, [decodeMessage, dispatch]);
```

**Good**

```js
pipe([decodeMessage, dispatch]);
```
