# No function as eager pipe input (`rubico/no-eager-function-pipe`)

Never pass a function (arrow, function expression, or variable/declaration holding a function) as the eager first argument of `pipe(f, [g])`.

## Formal patterns

In Rubico, `pipe` is polymorphic on its first argument:
- When the first argument is **non-function data** `a`, `pipe(a, [f, g])` **executes** immediately (`g(f(a))`).
- When the first argument is a **function** `f`, `pipe(f, [g])` **composes** instead of running — silently returning a new function without calling `f` or `g`.

| Intent | Bad | Good |
| --- | --- | --- |
| Call `f()`, pass result to `g` (`g(f())`) | `pipe(f, [g])` | `pipe([f, g])()` |
| Pass the function `f` itself to `g` (`g(f)`) | `pipe(f, [g])` | `const h = pipe([g]); h(f)` (or `g(f)` for one stage) |

---

## Why this rule exists

1. **Prevents silent no-op bugs:**
   `pipe(getResponse, [respond, createServer])` does **not** run `getResponse()` and does **not** pass `getResponse` into `respond` — it returns an uncalled composed function. Your tests or startup code silently skip execution without throwing an error.

2. **Debug-friendly execution (`tap` logging & breakpoints):**
   Writing `pipe([f, g])()` makes the pipeline explicit and runnable: you can drop `tap(console.log)` or set a debugger breakpoint right after `f` to inspect what `f()` returned before `g` receives it:

   ```js
   pipe([
     f,
     tap((x) => console.log("after f:", x)), // inspect f()'s return value
     g,
   ])();
   ```

   And when passing a handler function `f` through configuration/server stages (`const h = pipe([g1, g2]); h(f)`), naming the composed pipeline lets you log or break on `f` and its transformed wrapper cleanly without overloading `pipe`'s first argument.

3. **Clear separation between composition and invocation:**
   Zero-arg invocation `pipe([...])()` immediately signals "run a pipeline with no initial input", while `pipe([...])` always means "build a reusable stage" — reducing cognitive load and keeping functions concise.

---

## Real-world examples

### 1. Zero-argument server / test setup

```js
// Bad: looks like eager pipe, actually composes createAcmeServer + testOrder without running
pipe(createAcmeServer, [
  testOrder,
  closeServer,
]);

// Good: invokes the pipeline immediately, easy to tap between stages
pipe([
  createAcmeServer,
  tap((server) => console.log("listening on", server.port)),
  testOrder,
  closeServer,
])();
```

### 2. Lazy token / nonce fetcher at start of a request

```js
// Bad: getFreshNonce is a function — pipe composes instead of fetching
const sendSigned = (payload) =>
  pipe(getFreshNonce, [
    (nonce) => signJws({ payload, nonce }),
    postToAcme,
  ]);

// Good: getFreshNonce() runs first and passes the nonce string downstream
const sendSigned = (payload) =>
  pipe([
    getFreshNonce,
    tap((nonce) => console.log("nonce:", nonce)),
    (nonce) => signJws({ payload, nonce }),
    postToAcme,
  ])();
```

### 3. Passing a handler function into a server builder

When you genuinely want to transform/pass a *function* value `handleRequest` through stages (never calling `handleRequest()` upfront):

```js
// Bad: ambiguous and flagged because handleRequest is a function
pipe(handleRequest, [withCors, createHttpServer]);

// Good: name the pipeline clearly, then call it with handleRequest
const serverOf = pipe([withCors, createHttpServer]);
const server = serverOf(handleRequest);
```

### 4. Single-stage function wrapper (`withBody(handler)`)

```js
// Bad
pipe(handleUpdate, [withBody]);

// Good: call directly — smaller and clearer
withBody(handleUpdate);
```
