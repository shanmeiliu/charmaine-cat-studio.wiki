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
