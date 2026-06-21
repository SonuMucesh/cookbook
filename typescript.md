# TypeScript Cheat Sheet — Funds / Transactions

Find your goal, grab the pattern. Top sections are the ones you'll reach for most.

---

## ⚡ Which method? (decide fast)

| I want to… | Use |
|---|---|
| Transform each item into something else | `.map()` |
| Keep only some items | `.filter()` |
| Collapse many items → one value or one object | `.reduce()` |
| Find one matching item | `.find()` |
| Check if any / all match | `.some()` / `.every()` |
| Loop over an object's keys + values | `Object.entries()` |
| Sort | `.sort((a, b) => ...)` |

---

## 1. `map` — transform each

Same number of items, each reshaped.

```ts
// pull one field out
const names = funds.map(f => f.name);

// reshape into a new object
const summary = funds.map(f => ({
  id: f.id,
  label: `${f.name} (${f.status})`,
}));
```

> **Gotcha:** returning an object literal needs parens — `map(f => ({ ... }))`. Without them JS reads `{` as the start of a function body.

---

## 2. `filter` — keep some

Fewer items, same shape. The predicate returns true/false.

```ts
const active = funds.filter(f => f.status !== 'Closed');

// chain filter → map
const activeNames = funds
  .filter(f => f.status === 'Investing')
  .map(f => f.name);
```

---

## 3. `reduce` → a number

Sum / count / min / max across a list.

```ts
// init value (0) goes LAST — easy to forget
const total = txns.reduce((sum, t) => sum + t.amount, 0);
```

> **The #1 fumble:** the second argument to `reduce` is the starting value. Forgetting it breaks on an empty array.

---

## 4. `reduce` → an object (grouping)

The big one. Totals per key, or grouping items into buckets.

```ts
// total amount per fund
const byFund = txns.reduce((acc, t) => {
  acc[t.fundId] = (acc[t.fundId] ?? 0) + t.amount;
  return acc;
}, {} as Record<string, number>);

// group whole items into buckets
const grouped = txns.reduce((acc, t) => {
  (acc[t.fundId] ??= []).push(t);
  return acc;
}, {} as Record<string, Transaction[]>);
```

> `?? 0` and `??= []` handle the first time a key is seen. Always `return acc`.

---

## 5. `async` / `await`

Fetch, wait, combine — in parallel where you can.

```ts
async function getSummary(id: string) {
  // Promise.all runs these in parallel
  const [fund, invs] = await Promise.all([
    fetchFund(id),
    fetchInvestments(id),
  ]);
  return { name: fund.name, count: invs.length };
}
```

> Sequential `await`s run one after another (slow). `Promise.all` fires them together, then you destructure the result array.

---

## 6. Errors & safety

Don't let one failure sink the whole batch.

```ts
// graceful: failed ones become null, then filter out
const results = await Promise.all(
  ids.map(id => getSummary(id).catch(() => null)),
);
return results.filter((r): r is Summary => r !== null);

// try/catch for a single operation
try {
  await doThing();
} catch (e) {
  console.error(e);
}
```

---

## 7. Validation — collect all errors

Gather every problem, don't stop at the first.

```ts
const errors: string[] = [];

if (!input.name?.trim()) errors.push('name required');
if (input.amount <= 0) errors.push('amount must be positive');
if (!/^\d{4}-\d{2}-\d{2}$/.test(input.date)) errors.push('bad date');

return errors.length
  ? { valid: false, errors }
  : { valid: true };
```

---

## 8. Typing — the thin layer

90% of what you'll need in a practical round.

```ts
// object shape
interface Fund {
  id: string;
  amount: number;
  status: FundStatus;
}

// fixed set of values
type FundStatus = 'Fundraising' | 'Investing' | 'Closed';

// function signature
function total(txns: Transaction[]): number {
  // ...
}

// optional (?) and nullable (| null)
interface X {
  note?: string;
  ref: string | null;
}
```

> No need for generics or conditional types here — the above covers almost everything.

---

## 9. Objects & sorting

Iterate objects, order results.

```ts
// turn an object into [key, value] pairs to iterate or map
Object.entries(byFund).map(([fundId, total]) => ({ fundId, total }));
Object.keys(obj);
Object.values(obj);

// sort: negative result = a comes first
[...txns].sort((a, b) => b.amount - a.amount); // descending
[...names].sort();                             // alphabetical
```

> **Gotcha:** `.sort()` mutates in place — spread `[...arr]` first if you need the original untouched.

---

## 10. Money & numbers

Fees, percentages, rounding.

```ts
// fee = amount * (pct / 100)
const fee = amount * (pct / 100);

// round to 2 decimals (avoids float drift)
const rounded = Math.round(fee * 100) / 100;

// guard a divide-by-zero
const avg = n === 0 ? 0 : sum / n;
```

---
