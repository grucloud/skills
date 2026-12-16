# Configure a fixed prefix or suffix (`rubico/no-template-prepend-append`)

Use `prepend` or `append` when a string has one changing part and one fixed part.

## Formal patterns

**Bad**

```js
(x) => `A${x}`;
```

**Good**

```js
prepend("A");
```

## Why this rule exists

### 1. Remove interpolation boilerplate

A template arrow binds an argument only to insert it into the string. A configured stage states which end changes and can be reused across filenames or paths. Use a formatter for multiple substitutions or deliberate type conversion.

### 2. Inspect the pipeline

Inspect the filename before appending the extension. If it already ends in `.csv`, this is where a duplicate extension originates.

```js
pipe([
  get("name"),
  tap((name) => console.log("Base filename", name)),
  append(".csv"),
]);
```

Set a breakpoint on the `console.log` line inside `tap`. Remove the tap after diagnosis.

## Real-world examples

**Bad**

```js
(x) => `/users/${x}`;
```

**Good**

```js
prepend("/users/");
```

**Bad**

```js
(x) => `SKU-${x}`;
```

**Good**

```js
prepend("SKU-");
```

**Bad**

```js
(name) => `${name}.csv`;
```

**Good**

```js
append(".csv");
```
