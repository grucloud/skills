# Run an effect for each item (`rubico/no-map-tap`)

Use `forEach` when each callback performs an effect and the original array should continue downstream.

## Formal patterns

**Bad**

```js
map(tap(A));
```

**Good**

```js
forEach(A);
```

## Why this rule exists

### 1. Avoid building a throwaway array

A mapped tap returns each item just so `map` can collect it again. `forEach(recordMetric)` removes the nested callback and preserves the input array. Check ordering requirements before using concurrent asynchronous effects.

### 2. Inspect the pipeline

Inspect the array after metric collection. To investigate an individual effect, place a breakpoint inside `recordMetric`.

```js
pipe([
  forEach(recordMetric),
  tap((jobs) => console.log("Jobs measured", jobs.length)),
  summarizeJobs,
]);
```

Set a breakpoint on the `console.log` line inside `tap`. Remove the tap after diagnosis.

## Real-world examples

**Bad**

```js
map(tap(recordMetric));
```

**Good**

```js
forEach(recordMetric);
```

**Bad**

```js
map(tap(invalidateCache));
```

**Good**

```js
forEach(invalidateCache);
```

**Bad**

```js
map(tap(notifySubscriber));
```

**Good**

```js
forEach(notifySubscriber);
```
