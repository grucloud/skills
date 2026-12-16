# Configure a comparison predicate (`rubico/no-strict-equality`)

Use `eq` with a fixed value and a resolver. Use `not` to invert the predicate.

## Formal patterns

**Bad**

```js
(x) => x === A;
```

**Good**

```js
eq(identity, A);
```

## Why this rule exists

### 1. Remove repeated comparison arrows

A predicate such as `eq(get("status"), 204)` can be shared by a filter and a branch. Use `identity` to compare the entire input. When both operands depend on the record, resolve them together before comparing.

### 2. Inspect the pipeline

Check both the status and its type. The string `"204"` and the number `204` can look identical in a log and still compare differently.

```js
pipe([
  get("status"),
  tap((status) =>
    console.log(
      "HTTP status",
      status,
      Object.prototype.toString.call(status)
    )
  ),
  eq(identity, 204),
]);
```

Set a breakpoint on the `console.log` line inside `tap`. Remove the tap after diagnosis.

## Real-world examples

**Bad**

```js
(x) => x === "ready";
```

**Good**

```js
eq(identity, "ready");
```

**Bad**

```js
(res) => res.status === 204;
```

**Good**

```js
eq(get("status"), 204);
```

**Bad**

```js
(job) => job.state !== "failed";
```

**Good**

```js
not(eq(get("state"), "failed"));
```
