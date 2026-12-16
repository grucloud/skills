# Raw input first (`rubico/no-eager-computed-pipe`)

Start every eager `pipe(a, [...])` from the raw input `a`, not a pre-computed expression, member access, indexed lookup, template interpolation, object with computed fields, or `undefined`.

## Formal patterns

| Pattern | Bad | Good |
| --- | --- | --- |
| Call expression | `pipe(f(a), [g])` | `pipe(a, [f, g])` |
| Member access | `pipe(a.b, [f])` | `pipe(a, [get("b"), f])` |
| Indexed lookup | `pipe(a[b], [f])` | `pipe(a, [callProp("at", b), f])` or `pipe(a, [get([b]), f])` |
| Template interpolation | ``pipe(`${a}b`, [f])`` | `pipe(a, [append("b"), f])` |
| Computed object fields | `pipe({ b: f(a) }, [g])` | `pipe(a, [all({ b: f }), g])` |
| Empty placeholder | `pipe(undefined, [f, g])` | `pipe([f, g])()` |

**Exemptions (allowed):**
- `Promise.resolve(a)` — wraps a value as a starting promise for an async pipeline.
- `process.env` / `process.argv` — process-level globals at an application entry point.

---

## Why this rule exists

1. **Debug-friendly pipelines (`tap` logging & breakpoints):**
   When every computation is a stage inside `[...]`, you can drop `tap(console.log)` or a `debugger` / breakpoint stage between *any* two steps — including right after the raw input — without restructuring your code or introducing temporary variables:

   ```js
   pipe(url, [
     tap((raw) => console.log("input:", raw)), // inspect raw input
     fetch,
     tap((res) => console.log("status:", res.status)), // or set a breakpoint here
     callProp("json"),
   ]);
   ```

   If you wrote `pipe(await fetch(url), [callProp("json")])`, the `fetch` call happens before `pipe` even starts, so you cannot tap its argument or insert a pipeline stage before it.

2. **Safe `tryCatch` error boundaries:**
   An expression in `pipe(f(a), [tryCatch(g, h)])` runs *before* `pipe` is entered. If `f(a)` throws synchronously or returns a rejected Promise, `pipe` rejects before `tryCatch` ever runs:

   ```js
   // Bad: if reader.cancel() rejects, tryCatch never catches it
   pipe(reader.cancel(), [tryCatch(identity, () => undefined)]);

   // Good: reader enters tryCatch first, so rejection is handled
   pipe(reader, [tryCatch((r) => r.cancel(), () => undefined)]);
   ```

3. **Smaller, flatter functions:**
   Extracting temporary `const` variables (`const x = f(a); return pipe(x, [g]);`) or nesting `a.b` / `f(a)` across lines inflates function bodies. Pushing every derivation into the stage list keeps functions a single expression.

---

## Real-world examples

### 1. HTTP fetch & JSON parsing

```js
// Bad
const fetchDirectory = (url) => pipe(fetch(url), [callProp("json")]);

// Good — insert tap(console.log) anywhere
const fetchDirectory = pipe([
  fetch,
  tap((res) => console.log("GET status:", res.status)),
  callProp("json"),
]);
```

### 2. Parsing environment variables at startup

```js
// Bad: pre-computed object before pipe
pipe(
  {
    domains: parseList(process.env.ACME_DOMAINS),
    httpPort: Number(process.env.HTTP_PORT ?? 80),
  },
  [tryCatch(startServer, onError)],
);

// Good: pass raw process.env, derive inside all({ ... })
pipe(process.env, [
  all({
    domains: pipe([get("ACME_DOMAINS", ""), parseList]),
    httpPort: pipe([get("HTTP_PORT", 80), Number]),
  }),
  tap(console.log), // inspect parsed config before starting
  tryCatch(startServer, onError),
]);
```

### 3. URL query parameters in an HTTP handler

```js
// Bad
const getEvents = ({ id, url }) =>
  pipe(url.searchParams, [Object.fromEntries, validateRange]);

// Good
const getEvents = ({ id, url }) =>
  pipe(url, [
    get("searchParams"),
    Object.fromEntries,
    tap((params) => console.log("query:", params)),
    validateRange,
  ]);
```

### 4. Reading a byte from a binary `Buffer` (DER / ASN.1 parsing)

```js
// Bad: indexed lookup evaluated before entering pipe
const readTlvLength = ({ buf, offset }) =>
  pipe(buf[offset + 1], [decodeLength]);

// Good
const readTlvLength = ({ buf, offset }) =>
  pipe(buf, [
    callProp("at", offset + 1),
    decodeLength,
  ]);
```

### 5. AST / object property traversal (ESLint rules)

```js
// Bad
const matchesKeys = (node) =>
  pipe(node.body.properties, [every(isIdentProp)]);

// Good
const matchesKeys = pipe([
  get("body.properties"),
  every(isIdentProp),
]);
```

### 6. Constructed URL paths

```js
// Bad: template literal built eagerly outside pipe
const readDirectory = (host) =>
  pipe(`${host}/directory`, [fetch, callProp("json")]);

// Good
const readDirectory = pipe([
  append("/directory"),
  fetch,
  callProp("json"),
]);
```

### 7. Zero-argument pipeline / test setup

```js
// Bad
pipe(undefined, [createAcmeServer, runTests]);

// Good
pipe([createAcmeServer, tap(console.log), runTests])();
```
