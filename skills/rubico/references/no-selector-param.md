# Select the input at the call site (`rubico/no-selector-param`)

Give the consumer the selected value. Let each caller choose how to obtain it.

## Formal patterns

**Bad**

```js
const A = (select) => pipe([select, B]);
A(get("C"));
```

**Good**

```js
const A = B;
pipe([get("C"), A]);
```

## Why this rule exists

### 1. Keep the consumer independent of the record

A loader that accepts a selector has to build a pipeline before it can do its job. A loader that accepts an ID works directly with an ID and can also follow `get("userId")` or `get("owner.id")`. This removes a function parameter and a configuration call.

### 2. Inspect the pipeline

Inspect the ID after selection. If it is missing, correct the caller’s field path before changing the loader.

```js
pipe([
  get("userId"),
  tap((id) => console.log("Selected user ID", id)),
  loadUser,
]);
```

Set a breakpoint on the `console.log` line inside `tap`. Remove the tap after diagnosis.

## Real-world examples

**Bad**

```js
const lookup = (select) => pipe([select, loadUser]);
lookup(get("userId"));
```

**Good**

```js
const lookup = loadUser;
pipe([get("userId"), lookup]);
```

**Bad**

```js
const price = (select) => pipe([select, formatMoney]);
price(get("total"));
```

**Good**

```js
const price = formatMoney;
pipe([get("total"), price]);
```

**Bad**

```js
const render = (select) => pipe([select, renderAvatar]);
render(get("photo"));
```

**Good**

```js
const render = renderAvatar;
pipe([get("photo"), render]);
```
