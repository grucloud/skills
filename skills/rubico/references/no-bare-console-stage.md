# Preserve the value when logging (`rubico/no-bare-console-stage`)

Wrap a logging callback in `tap` whenever the next stage needs the current value.

## Formal patterns

**Bad**

```js
pipe([A, (x) => console.log(x), B]);
```

**Good**

```js
pipe([A, tap((x) => console.log(x)), B]);
```

## Why this rule exists

### 1. Keep the observer separate

A bare `console.log` returns `undefined`, so the next stage loses its input. A successful `tap` passes that input through. Adding a log takes one line and leaves both neighboring functions unchanged.

### 2. Inspect the pipeline

Check the row count before validation. At the breakpoint, inspect the first row to see whether parsing produced the expected columns.

```js
pipe([
  parseCSV,
  tap((rows) => console.log("Row count", rows.length)),
  validateRows,
]);
```

Set a breakpoint on the `console.log` line inside `tap`. Remove the tap after diagnosis.

## Real-world examples

**Bad**

```js
pipe([parseCSV, (x) => console.log(x), validateRows]);
```

**Good**

```js
pipe([parseCSV, tap((x) => console.log(x)), validateRows]);
```

**Bad**

```js
pipe([countJobs, (x) => console.log(x), updateGauge]);
```

**Good**

```js
pipe([countJobs, tap((x) => console.log(x)), updateGauge]);
```

**Bad**

```js
pipe([decodeFrame, (x) => console.log(x), renderFrame]);
```

**Good**

```js
pipe([decodeFrame, tap((x) => console.log(x)), renderFrame]);
```
