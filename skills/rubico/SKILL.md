---
name: rubico
description: Write or review JavaScript built with Rubico pipelines (pipe, all, assign, switchCase, tryCatch, map, filter, rubico/x). Use for any code that imports rubico, in any repo.
---

# Rubico pipelines

Apply this style across the entire repo — library modules, examples, test helpers, and test files alike.

## Core philosophy: DATA FIRST

**Data first is the #1 rule of Rubico.** Always put the raw data first (`pipe(data, [stage1, stage2, ...])`) and flow it left-to-right through stages. Never put the data last or wrap pre-transformed expressions:

- Start eager pipelines from raw data: `pipe(body, [normalize, validated(save)])`, not `pipe(normalize(body), [...])`, `pipe([() => normalize(body), ...])()`, or `pipe(fetchAuthz(cfg)(url), [...])` (write `pipe(url, [fetchAuthz(cfg), ...])`). When a pipeline genuinely has no initial input (such as a zero-argument setup or test block), write `pipe([createAcmeServer, ...])()`, never `pipe(undefined, [...])`.
- Never manipulate, parse, default, or derive values inside the eager first argument of `pipe(...)` — pass the raw source (`process.env`, raw options object) directly and transform fields inside the pipeline with `all({ ... })` or `assign({ ... })`: `pipe(process.env, [all({ domains: pipe([get("ACME_DOMAINS", ""), parseList]), httpPort: pipe([get("HTTP_PORT", 80), Number]) }), tryCatch(start, report)])`, not `pipe({ domains: parseList(process.env.ACME_DOMAINS), httpPort: Number(process.env.HTTP_PORT ?? 80) }, [...])`.
- Never call a combinator or curried helper in data-last form (`fn(cfg)(data)`, `switchCase([...])(data)`, `find(get("error"))(get("challenges", [])(body))`, `() => loadOrRenewCertificate({ renewBeforeDays })({ certPath, renew })`): feed the data into `pipe` first instead (`pipe(data, [switchCase([...])])`, `pipe(body, [get("challenges", []), find(get("error"))])`, `pipe({ certPath, renew }, [loadOrRenewCertificate({ renewBeforeDays }), ...])`).
- Never write inside-out nested wrapper calls like `({ token }) => unlink(join(challengeDir, token))`, `(cn) => derSequence([derSet([derSequence([derOid(OID_CN), derUtf8String(cn)])])])`, or `(items) => derTag(0x30)(Buffer.concat(items))` — express every step left-to-right in a `pipe([...])` (`pipe([get("token"), joinIn(challengeDir), unlink])`, `pipe([derUtf8String, (value) => [derOid(OID_CN), value], derSequence, wrap, derSet, wrap, derSequence])`, `pipe([Buffer.concat, derTag(0x30)])`).
- At the entry point, start directly from the raw inputs (`process.argv`, `process.env`, `{ domains, contact }`) and derive defaults or computed fields inside `all({ ... })` or `assign({ ... })`: `pipe(process.argv, [all({ base: get(2, "origin/main"), root: () => root }), tryCatch(main, report)])`.
- Inside `assign({ ... })` and `all({ ... })`, pipe extracted fields data-first instead of wrapping destructured calls: write `assign({ fresh: pipe([get("acmeServer.directoryUrl"), getFreshNonce]) })`, not `assign({ fresh: ({ acmeServer }) => getFreshNonce(acmeServer.directoryUrl) })`.

## Rule #2: Design functions for currying and composition

**Design every function around currying before writing its body.** Separate configuration (fixed options known upfront) from the data flowing through the pipeline, one concern per parameter list: `({ config }) => pipe([...])` or `(fixed) => (data) => ...`.

- Never mix configuration and piped data in one parameter object (`startChallengeHttpServer({ port, challenges })`, requiring `({ challenges }) => startChallengeHttpServer({ port: httpPort, challenges })`): curry the config first (`startChallengeHttpServer({ port })`) so it returns a pipeline stage: `pipe([get("challenges"), startChallengeHttpServer({ port: httpPort })])`.
- Accept only the data value the function actually transforms, not the caller's container shape — move field extraction (`get("challenges")`) out to the caller so the function works directly standalone as well (`pipe(challenges, [startChallengeHttpServer({ port: 0 })])`).
- Keep options objects for configuration, not mixed with the piped data: `loadOrRenewCertificate({ renewBeforeDays })` expects `{ certPath, renew }`, `output("git")` takes `args`, and `joinIn("account.json")` takes `dir` (`assign({ accountPath: pipe([get("stateDir"), joinIn("account.json")]) })` rather than `({ stateDir: dir }) => joinIn(dir)("account.json")`).
- Name reusable helpers by partial application: `const pnpm = run("pnpm");`, `const joinAccount = joinIn("account.json");`. Replace one-off argument-binding lambdas like `(dir) => join(dir, prefix)` with a curried helper (`joinIn(prefix)`), and extract repeated helpers (`joinIn`, `makeTempDir`, `closeHttpServer`) into a shared module (e.g. `test/helpers.js`) instead of duplicating them across files.

## Shape of a pipeline

- Take inputs explicitly, as parameters, not from module globals: `const rootName = pipe([readPackage, get("name")])` called with `rootName(root)`, rather than a function reading a global `root`.
- Run work that closes over its inputs with an eager pipe, `pipe(value, [...])`: `const checkProperties = ({ listings, from, to }) => pipe(listings, [map(checkProperty)]);`. Use `pipe([...])` for reusable stages that take the value of the preceding stage.
- When a function passes its whole input to the pipe, unchanged, it is that pipeline: `const testChanged = pipe([assign({ since }), ...])`, not `const testChanged = ({ base, root }) => pipe({ base, root }, [...])`: the first stage receives that input already. Don't destructure fields a stage only forwards. Keep the eager form for a pipe that starts from something else, such as one field or a value it reads.
- Take a parameter a later stage needs from the scope, rather than carrying it through the pipe: `({ month, count }) => pipe(month, [firstDay, toDate, (first) => new Date(Date.UTC(first.getUTCFullYear(), first.getUTCMonth() + count)), ...])`, not `pipe([assign({ first: pipe([get("month"), firstDay, toDate]) }), ({ first, count }) => ..., ...])`. An `assign` or a `get` that only keeps a parameter for a later stage adds an object and a stage for nothing; the pipe starts from the one value it transforms.
- Avoid block-bodied functions with local `const` variables just to compute an intermediate value before returning a `pipe`: write `const isWithinDir = pipe([resolve, relativeTo, (toRel) => pipe([toRel, ...])])`, not `(baseDir) => { const resolvedBase = resolve(baseDir); return pipe([...]); }`.
- A function's body is one expression, no block with local `const`s, its helper stages included: a factory that defines its stages over its configuration, `({ root, apiResponse }) => { const fileResponse = all({ ... join(root, path) ... }); const fileOrPage = pipe([...fileResponse...]); return switchCase([...]); }` or `({ fetch }) => { const get200 = pipe([(url) => fetch(url), ...]); return switchCase([...]); }`, moves each one to the module, curried with the configuration it uses, `const fileResponse = (root) => all({ ... })`, `const get200 = (fetch) => pipe([...])`, and returns the expression that uses them, `({ root, apiResponse }) => switchCase([isApi, apiResponse, fileOrPage(root)])`. Keep a block only for what must be created once per call and shared by the functions it returns, such as the prepared statements of a database: `({ db }) => { const statements = { one: db.prepare("...") }; return { getOne: ... }; }`.
- Extract a nested object once at the start of a pipe (`get("body", {})`, then `get("detail")`) rather than repeating dotted paths (`get("body.detail")`, `get("body.type")`) across later stages.
- Fetch static or once-per-client dependencies upfront and pass them explicitly into factories (`createAcmeClient` -> `fetchDirectory` -> `buildClient({ ... })(directory)`) rather than lazily caching and mutating promise state inside closures.
- The value of an eager pipe must not be a function: `pipe(f, g)` composes. A promise value is awaited.
- Seed the state before deriving fields, `(events) => ({ events })`, then `assign({ overrides: pipe([get("events"), filter(isException)]) })`. Use `all({ ... })` to build an object of several derivations of the same value.
- Replace a field of an object with `assign`, which keeps the other fields: `const parseImages = assign({ images: pipe([get("images"), JSON.parse]) })` for a database row with a JSON column, rather than taking the field out and spreading the rest back, `({ images, ...photo }) => ({ ...photo, images: JSON.parse(images) })`.
- Rubico `assign` shallow-clones the object: derive all fields a closure needs via `assign` before attaching listeners or callbacks in `tap` (`tap((state) => state.server.on("request", handleRequest(state)))`), rather than mutating state later with `tap((state) => Object.assign(state, ...))`.

## Stages

- Pass a function directly rather than wrapping it: `resolve`, not `() => resolve()`; `createAcmeServer`, not `() => createAcmeServer()`; `JSON.parse`, not `(text) => JSON.parse(text)`.
- Stages that need `this` stay wrapped: `(name) => libraries.has(name)`, `(id) => statements.one.get(id)`, `(item) => list.push(item)`. A bare `libraries.has` or `list.push` loses its receiver.
- Use `callProp` for a method call on the value, with its arguments: `callProp("split", "\n")` rather than `(text) => text.split("\n")`; `pipe([get("event"), callProp("isRecurring")])` for a nested call.
- Use `prepend` and `append` from `rubico/x` for strings and arrays: `map(prepend("  "))` rather than `map((name) => \`  ${name}\`)`. Note that `prepend`/`append` expect a string or Array, so convert numbers with `String` first.
- `get("path", default)` reads with a default; `get(["scripts", script])` reads a path with a dynamic key.
- Turn an object read through its methods into a plain one before reading its fields: `get("from")` reads a property, not a method, so on `url.searchParams`, a `URLSearchParams`, it gives `undefined`. Start the pipe with `Object.fromEntries`, then read with `get` and add with `assign`: `pipe(url.searchParams, [Object.fromEntries, assign({ property: () => statements.published.get(id) }), switchCase([not(get("property")), notFound("Property not found."), ...])])`, rather than `all({ from: callProp("get", "from"), to: callProp("get", "to") })` field by field. The same for `Headers` and `FormData`, iterables of entries, and `Object.fromEntries(map)` for a `Map`.

## Collections and comparisons

- Use `map`, `map.series` (for sequential async iteration instead of custom recursive helpers), `map.pool` (for bounded concurrency), `filter`, `flatMap`, `some`, `every`. Take one field from each item with `pluck("name")` rather than `map(get("name"))`; `pick(["id", "name"])` keeps keys of one object and returns an object — use `pick(["status"])` rather than `({ status }) => ({ status })`, and combine `assign` + `pick` to enrich and project an object in a pipeline.
- Compare with `eq`, `gt`, `gte`, `lt`, `lte`: `eq(get("status"), "available")`, `gt(size, 0)`, rather than `(count) => count > 0`. In `rubico@2.x`, `eq(left, right)` invokes `left` on the input and compares against `right` as a value — do not pass a second getter like `eq(get("a"), get("b"))`. Check emptiness with `isEmpty` / `not(isEmpty)`.
- Check membership with `isIn` from `rubico/x`, given the container only: `const isPropertyKind = isIn(["flat", "house"]);` rather than `(value) => ["flat", "house"].includes(value)`. On a string container it matches substrings: keep the container an array or a `Set`.
- Compose predicates with `and`, `or`, `not`, `every`, and `some`, and check types/emptiness with `isString`, `isObject`, `isEmpty` from `rubico/x` rather than writing inline JS `&&`, `||`, `!`, `typeof`, or `.every(...)`: e.g. `and([gt(size, 0), lte(size, 253), pipe([callProp("split", "."), every(isValidLabel)])])` instead of `(ascii) => ascii.length > 0 && ascii.length <= 253 && ascii.split(".").every(isValidLabel)`.
- `flatten` splits strings into characters: build argument lists with array spreads, `["--filter", name]` via `flatMap`, not `flatten`.
- Avoid regular expressions in predicates and parsers: use a native API that parses or checks the value, `new URL()` and `URL.canParse` for a link, `Object.fromEntries` for the params of a query, `Temporal.PlainDate.from(value, { overflow: "reject" })` compared with its `toString()` for a `YYYY-MM-DD` date. `URLPattern` reads the parts of one URL, but a router matching every request keeps regexes compiled once: in Node 26, `URLPattern` matches about 80 times slower than a compiled `RegExp`. Where no parser checks the format, parse then write back, the value valid when the round trip gives it back: `String(Number(value)) === value` for a whole number without a sign, zeros or spaces, and in the browser (where Temporal isn't everywhere), `new Date(Date.parse(value)).toISOString().slice(0, 10) === value` for a day. String methods for the rest, `startsWith`, `endsWith`, `includes`, `split`, `trim`, often through `callProp`. Keep a regular expression only for a format nothing native covers, such as a slug, an email, or a phone number, short and anchored.
- Handle dates with `Temporal`, native in Node 26, rather than strings or `Date`: no slicing, gluing, or text comparison of dates. Build a civil date or date-time with `Temporal.PlainDate` or `Temporal.PlainDateTime`, take a day with `Temporal.PlainDate.from(value)`, move one with `.add({ days })`, count days with `.until(other).days`, and compare with `Temporal.PlainDateTime.compare(a, b)` (which accepts dates, date-times, and `YYYY-MM-DD` strings). Turn a value into a string with `toString()` only at the output boundary.

## Control flow and effects

- Branch with `switchCase`, conditional side effects with `tap.if`, recoverable failures with `tryCatch`. No `if` or `throw` statements in pipelines; a failing asynchronous operation is a rejected promise. Always pass the raw value into `pipe(reader, [tryCatch((r) => r.cancel(), () => undefined)])` rather than `pipe(reader.cancel(), [tryCatch(identity, () => undefined)])`: an eager `pipe` awaits a promise first argument before entering `tryCatch`, so its rejection bypasses the catcher.
- Wrap a side effect in `tap` so the value passes through and the stage reads as a side effect: `tap((error) => console.error(error.message))`, `tap(callProp("exec", sql))`. For each item, `forEach(run)` rather than `map(tap(run))`. Don't hide a side effect in a stage whose return value is discarded, such as `() => console.error(...)`.
- Return promises from stages and let Rubico sequence them; no `async`/`await` in pipelines, including functions passed to `tryCatch`.
- A pipe whose stages are all synchronous returns a plain value, not a promise: don't call `.catch` on it. Handle failures with `tryCatch` at the boundary.
- Since Rubico's `assign` returns a plain object (`{ ...object, ...result }`), when constructing an `Error` with metadata, derive the message and fields in the pipe and attach them to `new Error(message)` with `Object.assign` in the final stage.

## Imports

- Import the main API from the default export, `import rubico from "rubico"; const { pipe, all, ... } = rubico;`. In Node ESM, import extensions from their files: `import callProp from "rubico/x/callProp.js";`.
- Use the version pinned in the package's `package.json` and check its API there.

## Review checklist

Before finishing, search the files changed for each pattern below, and fix each hit by changing the function it calls, its signature included, not by wrapping it: the rules are about the shape of functions as much as about their bodies. The patterns are for `grep -nE`; a hit may be a false positive, read it.

1. A lambda that only repacks its argument into an options object, `(readAlbum) => photosResource({ db, readAlbum })`, `(applied) => migrate({ db, applied })`: curry the function, configuration first, `photosResource({ db })`, `migrate(db)`. `\(?[a-zA-Z]+\)? => [a-zA-Z.]+\(\{[^}]*\}\)`
2. A call in data-last form, `filter(...)(properties)`, `forEach(...)(items)`, `text(12, 16)(file)`: feed the data into `pipe` first. `\)\([a-z][A-Za-z.]*\)`
3. An eager pipe starting from a computed value, `pipe(fetch(url), [...])`, `pipe(statements.one.get(id), [...])`, `` pipe(`${a}...`, [...]) ``: start from the raw input and make the computation a stage. `pipe\([a-zA-Z.]+\(|pipe\(`
4. An eager pipe whose value is a function, `pipe(getResponse, [respond, createServer])`: it composes, it doesn't run. Name the pipeline and call it with the function, `const serverOf = pipe([respond, createServer]); serverOf(getResponse)`. Read each `pipe(name, [` whose `name` is a function.
5. A block body, a factory defining stages over its configuration: move them to the module, curried with it. `=> \{$`
6. Inline operators and statements in place of combinators: `and`, `or`, `not`, `eq`, `lt`, `switchCase`, `isFunction`, `tryCatch`, a rejected promise. ` === | !== | && | \|\| | \? .* : |typeof |=> !|\basync |\bawait |\bthrow |\bif \(`
7. A wrapper around a function passed as it is, `(value) => value`, `() => createAcmeServer()`, `(text) => JSON.parse(text)`: `identity`, `createAcmeServer`, `JSON.parse`. A method that needs its `this`, `(id) => statements.one.get(id)` or `(item) => list.push(item)`, stays wrapped, and so does `(error) => Promise.reject(error)`. `\(\) => [a-zA-Z.]+\(\)|\(?[a-z]+\)? => [a-zA-Z.]+\([a-z]+\),?$|\(([a-z]+)\) => [a-z]+,?$`
8. A regular expression where a native parser or a string method does: `/\^|new RegExp|\.test\(|replaceAll\(/`
9. An object-building lambda deriving multiple fields from the same value, `(state) => ({ url: state.baseUrl, port: state.server.address().port })`, or a destructuring field-call/pipe lambda like `({ x }) => fn(x.y)` or `({ x }) => pipe(x, [...])`: use `all({ ... })`, `pick([...])`, `assign({ ... })`, `pipe([get("x.y"), fn])`, or `pipe([get("x"), ...])`. `=> \(\{|\(\{ [^}]+ \}\) => [a-zA-Z.]+\(`

Prefer the combinator that matches the data flow over the shortest code. See [GruCloud core](https://github.com/grucloud/grucloud/tree/main/packages/core) for examples of the style.
