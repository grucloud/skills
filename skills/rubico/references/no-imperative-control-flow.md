# Express control flow with stages (`rubico/no-imperative-control-flow`)

Use `switchCase` for branches, `tryCatch` for recovery and collection operations for iteration.

## Formal patterns

**Bad**

```js
async (x) => B(await A(x));
```

**Good**

```js
pipe([A, B]);
```

## Why this rule exists

### 1. Give each function one job

A function that loads, branches and handles errors forces readers to track several paths at once. Named stages let you test the loader, each branch and recovery independently. Use `map.series` for ordered asynchronous work. A pipeline can return synchronously, so preserve a promised return when the caller requires one.

### 2. Trace a single branch

Place a tap only in the cache-hit branch. If the breakpoint never fires, check the predicate before investigating the cache reader.

```js
switchCase([
  isCached,
  pipe([
    tap((req) => console.log("Cache hit", req.method)),
    readCache,
  ]),
  fetchPage,
]);
```

## Real-world examples

**Bad**

```js
async (id) => renderUser(await loadUser(id));
```

**Good**

```js
pipe([loadUser, renderUser]);
```

**Bad**

```js
function route(req) {
  if (isCached(req)) return readCache(req);
  return fetchPage(req);
}
```

**Good**

```js
const route = switchCase([isCached, readCache, fetchPage]);
```

**Bad**

```js
for (const row of rows) saveSync(row);
```

**Good**

```js
pipe(rows, [forEach(saveSync)]);
```

### Recover from a parsing error

**Bad**

```js
function readSettings(text) {
  try {
    return JSON.parse(text);
  } catch (error) {
    return defaults;
  }
}
```

**Good**

```js
const readSettings = tryCatch(JSON.parse, () => defaults);
```

Keep validation outside this recovery step so a validation error still reaches the caller.
