# Describe only the fields that change (`rubico/no-manual-spread-assign`)

Use `assign` with a resolver for each field that needs a new value.

## Formal patterns

**Bad**

```js
({ A, ...rest }) => ({ ...rest, A: B(A) });
```

**Good**

```js
assign({ A: pipe([get("A"), B]) });
```

## Why this rule exists

### 1. Remove copying boilerplate

Rest destructuring and spreading force readers to reconstruct which fields survive. A resolver isolates the change and can be tested on its own. Each resolver reads the original record. Use another `assign` when a calculation depends on an updated field.

### 2. Inspect the pipeline

Inspect the rounded price before calculating tax. Moving the tap before the first update shows the original price.

```js
pipe([
  assign({ price: pipe([get("price"), roundCents]) }),
  tap((item) => console.log("Rounded price", item.price)),
  assign({ tax: calculateTax }),
]);
```

Set a breakpoint on the `console.log` line inside `tap`. Remove the tap after diagnosis.

## Real-world examples

**Bad**

```js
({ email, ...rest }) => ({ ...rest, email: normalizeEmail(email) });
```

**Good**

```js
assign({ email: pipe([get("email"), normalizeEmail]) });
```

**Bad**

```js
({ price, ...rest }) => ({ ...rest, price: roundCents(price) });
```

**Good**

```js
assign({ price: pipe([get("price"), roundCents]) });
```

**Bad**

```js
({ tags, ...rest }) => ({ ...rest, tags: deduplicate(tags) });
```

**Good**

```js
assign({ tags: pipe([get("tags"), deduplicate]) });
```
