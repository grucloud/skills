# Derive an updated record (`rubico/no-object-assign-mutation`)

Use Rubico `assign` to produce an updated object while preserving the original top-level fields.

## Formal patterns

**Bad**

```js
Object.assign(A, { B: C });
```

**Good**

```js
pipe(A, [assign({ B: () => C })]);
```

## Why this rule exists

### 1. Keep earlier values available

When `Object.assign` mutates a shared order, every reference sees the new status. A fresh record lets callers compare the before and after values. Nested objects remain shared. The rule allows attaching metadata to a newly created Error.

### 2. Inspect the pipeline

Pause after the update and compare `order.status` with `updated.status`. Only the derived record should have the new status.

```js
pipe(order, [
  assign({ status: () => "paid" }),
  tap((updated) =>
    console.log("Order status", order.status, updated.status)
  ),
]);
```

Set a breakpoint on the `console.log` line inside `tap`. Remove the tap after diagnosis.

## Real-world examples

**Bad**

```js
Object.assign(order, { status: "paid" });
```

**Good**

```js
pipe(order, [assign({ status: () => "paid" })]);
```

**Bad**

```js
Object.assign(profile, { verified: true });
```

**Good**

```js
pipe(profile, [assign({ verified: () => true })]);
```

**Bad**

```js
Object.assign(job, { attempts: 0 });
```

**Good**

```js
pipe(job, [assign({ attempts: () => 0 })]);
```
