# Express exclusions directly (`rubico/no-filter-not`)

Use `filterOut` with a predicate that identifies the items to discard.

## Formal patterns

**Bad**

```js
filter(not(A));
```

**Good**

```js
filterOut(A);
```

## Why this rule exists

### 1. Remove a layer of negation

Reading `filter(not(isArchived))` requires reversing the meaning of the predicate to determine which records survive. `filterOut(isArchived)` names the exclusion directly and keeps the predicate reusable.

### 2. Inspect the pipeline

Check the count after exclusion. At the breakpoint verify that a known archived record has disappeared and a current record remains.

```js
pipe([
  filterOut(isArchived),
  tap((records) => console.log("Current records", records.length)),
  renderList,
]);
```

Set a breakpoint on the `console.log` line inside `tap`. Remove the tap after diagnosis.

## Real-world examples

**Bad**

```js
filter(not(isArchived));
```

**Good**

```js
filterOut(isArchived);
```

**Bad**

```js
filter(not(isDuplicate));
```

**Good**

```js
filterOut(isDuplicate);
```

**Bad**

```js
filter(not(hasExpired));
```

**Good**

```js
filterOut(hasExpired);
```
