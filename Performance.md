Next optimization: fix `POST /orders` so it does **not fetch each product twice**.

Right now the handler does:

```text
loop items → SELECT product to calculate total
INSERT order
loop items again → SELECT product again to insert order_items
```

For one item, that is already 2 product queries. For 5 cart items, that becomes 10 product queries.

Better:

```text
loop items once
  SELECT product
  store product info in memory
  calculate total

INSERT order

loop stored product info
  INSERT order_items
```

This should reduce DB round trips and improve order creation.

Give Codex this prompt, or I can give you copy/paste code if Codex is still unstable:

```text
You are working in charmaine-cat-studio.

Goal:
Optimize POST /orders by avoiding duplicate product lookups.

Current issue:
create_order currently fetches each product twice:
1. once to calculate total_cents
2. again to insert order_items

Change:
Fetch each product once, store needed product data in memory, then reuse it for order_items insert.

Requirements:
- Keep transaction behavior.
- Keep validation:
  - items cannot be empty
  - quantity must be > 0
  - product must exist and be active
- Preserve response shape.
- Do not change DB schema.
- Do not change PayPal flow.
- Keep code simple and readable.

Implementation idea:
Create local struct:

struct OrderProductLine {
    product_id: Uuid,
    product_name: String,
    unit_price_cents: i32,
    quantity: i32,
    line_total_cents: i32,
}

In create_order:
- Build Vec<OrderProductLine>
- Calculate total_cents from lines
- Insert order
- Insert order_items using lines without another SELECT

Quality:
Run:
cargo fmt
cargo check

After implementation, benchmark:
catbench POST /orders before/after if possible.

Expected commit message:
Optimize order creation product lookup
```
Codex’s change looks correct and nicely scoped.

It changed `/orders` from:

```text
SELECT product once to calculate total
SELECT product again to insert order_items
```

to:

```text
SELECT product once
store product info in Vec<OrderProductLine>
reuse it for order_items insert
```

That should reduce DB round trips, especially for carts with multiple items.

Test API still works:

```bash
cd ~/Documents/charmaine-cat-studio/apps/api
cargo fmt
cargo check
cargo run
```

In another terminal:

```bash
curl -X POST http://localhost:8080/orders \
  -H "Content-Type: application/json" \
  -d '{"items":[{"product_id":"8704b2c1-ca40-4dd6-a2e0-5445e3bad6e9","quantity":1}]}' | jq
```

Then benchmark:

```bash
cd ~/Documents/catbench

./catbench run \
  --url http://localhost:8080/orders \
  --method POST \
  --duration 10s \
  --concurrency 10 \
  --header "Content-Type: application/json" \
  --body '{"items":[{"product_id":"8704b2c1-ca40-4dd6-a2e0-5445e3bad6e9","quantity":1}]}' \
  --save results/orders-after-single-product-lookup.json
```

Compare against your previous pool-20 result:

```bash
./catbench compare \
  results/orders-dbpool20.json \
  results/orders-after-single-product-lookup.json
```

Expected improvement may be small for one-item orders, because it only removes one SELECT. The improvement should be more visible with multi-item carts.

Codex’s change looks correct and nicely scoped.

It changed `/orders` from:

```text
SELECT product once to calculate total
SELECT product again to insert order_items
```

to:

```text
SELECT product once
store product info in Vec<OrderProductLine>
reuse it for order_items insert
```

That should reduce DB round trips, especially for carts with multiple items.

Test API still works:

```bash
cd ~/Documents/charmaine-cat-studio/apps/api
cargo fmt
cargo check
cargo run
```

In another terminal:

```bash
curl -X POST http://localhost:8080/orders \
  -H "Content-Type: application/json" \
  -d '{"items":[{"product_id":"8704b2c1-ca40-4dd6-a2e0-5445e3bad6e9","quantity":1}]}' | jq
```

Then benchmark:

```bash
cd ~/Documents/catbench

./catbench run \
  --url http://localhost:8080/orders \
  --method POST \
  --duration 10s \
  --concurrency 10 \
  --header "Content-Type: application/json" \
  --body '{"items":[{"product_id":"8704b2c1-ca40-4dd6-a2e0-5445e3bad6e9","quantity":1}]}' \
  --save results/orders-after-single-product-lookup.json
```

Compare against your previous pool-20 result:

```bash
./catbench compare \
  results/orders-dbpool20.json \
  results/orders-after-single-product-lookup.json
```

Expected improvement may be small for one-item orders, because it only removes one SELECT. The improvement should be more visible with multi-item carts.

```bash
[charmaineliu:~/Documents/catbench]$ cd ~/Documents/catbench                                           (main✱) 

./catbench run \
  --url http://localhost:8080/orders \
  --method POST \
  --duration 10s \
  --concurrency 10 \
  --header "Content-Type: application/json" \
  --body '{"items":[{"product_id":"8704b2c1-ca40-4dd6-a2e0-5445e3bad6e9","quantity":1}]}' \
  --save results/orders-after-single-product-lookup.json
Target: http://localhost:8080/orders
Method: POST

Requests:     34094
Concurrency:  10
Success:      34094
Errors:       0
Duration:     10.001278s
RPS:          3408.96

Latency:
p50:          2.587ms
p95:          4.23ms
p99:          7.5ms
max:          198.394ms

Status Codes:
200:          34094
[charmaineliu:~/Documents/catbench]$ ./catbench compare \                                              (main✱) 
  results/orders-dbpool20.json \
  results/orders-after-single-product-lookup.json
Catbench Compare

Target:
baseline:  http://localhost:8080/orders
candidate: http://localhost:8080/orders

RPS:
baseline:  3145.17
candidate: 3408.96
change:    +8.39%

Latency:
p50: baseline 2.87ms -> candidate 2.59ms (-9.73%)
p95: baseline 4.09ms -> candidate 4.23ms (+3.49%)
p99: baseline 8.33ms -> candidate 7.50ms (-9.99%)
max: baseline 152.29ms -> candidate 198.39ms (+30.28%)

Success:
baseline:  31458
candidate: 34094

Errors:
baseline:  0
candidate: 0
rate diff: +0.00 percentage points
```
This is exactly the kind of result you want to see.

### What changed?

```text id="j7j0e2"
Before: 3145 RPS
After:  3409 RPS

Gain: +8.39%
```

For a change that literally removed **one SQL query per order**, an 8.4% improvement is actually quite respectable.

---

### Why is the gain not bigger?

Because your order flow still does:

```text id="e0s4wc"
BEGIN TRANSACTION

SELECT product

INSERT order

INSERT order_item

COMMIT
```

So you're still doing:

```text id="j2v8v4"
1 SELECT
2 INSERTs
1 COMMIT
```

The removed query was only one part of the work.

---

### This is a great interview story

You now have a real measured optimization:

```text id="m6q0jv"
Observed duplicate database lookups
↓
Removed redundant product query
↓
Benchmark before/after with Catbench
↓
Throughput improved 8.4%
```

That's much stronger than:

```text id="p65dwf"
"I optimized some code"
```

because you have numbers.

---

### Commit this

I'd absolutely commit this:

```bash id="jchb5k"
git add apps/api/src/main.rs
git commit -m "Optimize order creation product lookup"
git push
```

---

### What should we optimize next?

At this point you've already done:

✅ Product cache (+365%)

✅ Orders index (12.6ms → 0.45ms query)

✅ Connection pool tuning (+10%)

✅ Remove duplicate product lookup (+8%)

The next thing I'd investigate is **the database write path itself**.

Specifically, I'd like to see:

```rust id="s84nrd"
create_order()
```

and answer:

```text id="wv43n0"
Can we reduce INSERT round trips?
```

Because currently for every order:

```text id="xw7zku"
INSERT order
INSERT order_item
INSERT order_item
INSERT order_item
...
```

If somebody buys 10 items:

```text id="br8m4s"
1 order insert
10 order_item inserts
```

That scales poorly.

---

### My recommended next project

Add a benchmark scenario with multiple cart items.

For example:

```json id="t5u8bz"
{
  "items": [
    {"product_id":"A","quantity":1},
    {"product_id":"B","quantity":1},
    {"product_id":"C","quantity":1}
  ]
}
```

Then compare:

```text id="ehfw3s"
1 item order
3 item order
5 item order
```

I suspect you'll quickly find that:

```text id="jlwm5i"
order_items inserts
```

become the next bottleneck.

That's where you'll start learning:

```text id="yqg2vh"
batch inserts
COPY
prepared statements
transaction tuning
```

which are very senior-backend topics.

So I'd commit this optimization, then make Catbench test multi-item carts next. That's the most likely place to find the next measurable win. 🚀
