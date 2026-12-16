# Preserve complete strings when flattening (`rubico/no-flatten`)

Use `flatMap` with a mapper that returns an array of complete output items.

## Formal patterns

**Bad**

```js
flatten(A);
```

**Good**

```js
pipe(A, [
  flatMap(
    switchCase([
      Array.isArray,
      (values) => [...values],
      (value) => [value],
    ])
  ),
]);
```

## Why this rule exists

### 1. Make the output shape explicit

Flattening a string can turn `"EU"` into two characters. Return `[code]` for a scalar code and return an array of tags directly for an existing group. For mixed inputs, the extra branch makes the distinction explicit. A shorter expression is only useful if it preserves the intended items.

### 2. Inspect the pipeline

Test with a two-letter region code. After the operation the first item should still be `"EU"`.

```js
pipe([
  flatMap((code) => [code]),
  tap((codes) => console.log("First region", codes[0])),
  renderRegions,
]);
```

Set a breakpoint on the `console.log` line inside `tap`. Remove the tap after diagnosis.

## Real-world examples

**Bad**

```js
flatten(regionCodes);
```

**Good**

```js
pipe(regionCodes, [flatMap((code) => [code])]);
```

**Bad**

```js
flatten(tagGroups);
```

**Good**

```js
pipe(tagGroups, [flatMap((tags) => [...tags])]);
```

**Bad**

```js
flatten(recipientLists);
```

**Good**

```js
pipe(recipientLists, [
  flatMap(
    switchCase([Array.isArray, identity, (address) => [address]])
  ),
]);
```
