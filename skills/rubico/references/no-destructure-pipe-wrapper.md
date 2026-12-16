# Move field selection into the pipeline (`rubico/no-destructure-pipe-wrapper`)

Start the pipeline with a getter when the destructured field only supplies its initial value.

## Formal patterns

**Bad**

```js
({ A }) => pipe(A, [B, C]);
```

**Good**

```js
pipe([get("A"), B, C]);
```

## Why this rule exists

### 1. Remove an unnecessary outer function

The wrapper introduces a parameter and a second call just to start the pipeline. A leading getter makes the whole transformation reusable. Keep a closure when another stage needs the original binding after the value has changed.

### 2. Inspect the pipeline

Check the filename before normalization. Moving the tap before the getter lets you inspect the full record instead.

```js
pipe([
  get("filename"),
  tap((name) => console.log("Original filename", name)),
  normalizePath,
  openFile,
]);
```

Set a breakpoint on the `console.log` line inside `tap`. Remove the tap after diagnosis.

## Real-world examples

**Bad**

```js
({ body }) => pipe(body, [decode, validate]);
```

**Good**

```js
pipe([get("body"), decode, validate]);
```

**Bad**

```js
({ rows }) => pipe(rows, [groupByDay, writeReport]);
```

**Good**

```js
pipe([get("rows"), groupByDay, writeReport]);
```

**Bad**

```js
({ filename }) => pipe(filename, [normalizePath, openFile]);
```

**Good**

```js
pipe([get("filename"), normalizePath, openFile]);
```
