# Declare the fields to keep (`rubico/no-manual-pick`)

Use `pick` when a new object contains only unchanged fields from the input.

## Formal patterns

**Bad**

```js
({ A, B }) => ({ A, B });
```

**Good**

```js
pick(["A", "B"]);
```

## Why this rule exists

### 1. Keep one list of fields

Destructuring and rebuilding an object duplicates each field name. With `pick`, a field can be added or removed in one place. Check how absent fields are represented if the consumer distinguishes missing properties from explicit `undefined`.

### 2. Inspect the pipeline

Check the output keys before serialization. The input may have many more fields than the public response should expose.

```js
pipe([
  pick(["id", "title"]),
  tap((record) =>
    console.log("Response keys", Object.keys(record))
  ),
  JSON.stringify,
]);
```

Set a breakpoint on the `console.log` line inside `tap`. Remove the tap after diagnosis.

## Real-world examples

**Bad**

```js
({ id, title }) => ({ id, title });
```

**Good**

```js
pick(["id", "title"]);
```

**Bad**

```js
({ city, country }) => ({ city, country });
```

**Good**

```js
pick(["city", "country"]);
```

**Bad**

```js
({ sku, quantity }) => ({ sku, quantity });
```

**Good**

```js
pick(["sku", "quantity"]);
```
