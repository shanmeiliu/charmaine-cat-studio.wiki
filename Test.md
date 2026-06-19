For this specific optimization, **one result is enough to prove the cache works**.

You now have:

**Before cache**:

* ~6,582 RPS
* p95 ~9.9ms
* p99 ~14.7ms 

**After cache**:

* ~30,639 RPS
* p95 ~2.68ms
* p99 ~4.66ms 

That's already a very clear win.

---

What I would do before moving on is run **2 more benchmark repetitions**.

Performance engineers rarely trust a single run.

For example:

```bash
./catbench run \
  --url http://localhost:8080/products \
  --duration 10s \
  --concurrency 50 \
  --save results/products-after-cache-run2.json

./catbench run \
  --url http://localhost:8080/products \
  --duration 10s \
  --concurrency 50 \
  --save results/products-after-cache-run3.json
```

What you want to see:

```text
Run 1: 30,639 RPS
Run 2: 29,900 RPS
Run 3: 31,100 RPS
```

A small variation is normal.

If you see:

```text
Run 1: 30k
Run 2: 18k
Run 3: 31k
```

then something strange is happening and deserves investigation.

---

After that, I'd save the results and move on.

The next optimization I'd tackle is actually **more educational than another cache**:

### Add indexes and benchmark

Check your tables:

```sql
\d products
\d orders
```

Look for indexes.

For example:

```sql
CREATE UNIQUE INDEX idx_products_slug
ON products(slug);
```

Then benchmark:

```bash
./catbench run \
  --url http://localhost:8080/products/mango-mission-shirt \
  --duration 10s \
  --concurrency 50
```

Because `/products/:slug` currently still goes to Postgres every time.

That gives you another measurable optimization story:

```text
Experiment 1:
In-memory cache
+365% throughput

Experiment 2:
Slug index
+X% throughput
-Y% latency
```

Those kinds of measured improvements are exactly what build strong senior-engineer instincts.

So my recommendation:

```text
✓ Commit cache
✓ Keep before/after benchmark files
✓ Run 2 more repetitions for confidence
✓ Next target: database indexes on products.slug
```

That's a very natural next step.


Yes, but before running it, let's verify whether `slug` is already protected by a constraint.

In PostgreSQL:

```sql
\d products
```

or

```sql
SELECT indexname, indexdef
FROM pg_indexes
WHERE tablename = 'products';
```

If you truly have **no index on slug**, then:

```sql
CREATE UNIQUE INDEX idx_products_slug
ON products(slug);
```

is exactly what I would add.

Why unique?

Because your application already treats slug as unique:

```text
/products/mango-mission-shirt
/products/rust-dev-cat
```

Two products with the same slug would be a bug.

The unique index gives you:

```text
✓ Faster lookup
✓ Enforces uniqueness
✓ Prevents bad data
```

---

Before creating it, let's measure the current performance.

Run:

```bash
./catbench run \
  --url http://localhost:8080/products/mango-mission-shirt \
  --duration 10s \
  --concurrency 50 \
  --save results/product-detail-before-index.json
```

Then create the index:

```sql
CREATE UNIQUE INDEX idx_products_slug
ON products(slug);
```

Then benchmark again:

```bash
./catbench run \
  --url http://localhost:8080/products/mango-mission-shirt \
  --duration 10s \
  --concurrency 50 \
  --save results/product-detail-after-index.json
```

Compare:

```bash
./catbench compare \
  results/product-detail-before-index.json \
  results/product-detail-after-index.json
```

One thing to keep in mind: your table currently has only about 5 products.

With 5 rows, the index may show **almost no improvement** because PostgreSQL can scan the whole table instantly.

That's actually an important lesson:

```text
Indexes are not magic.
They help when data size grows.
```

If you want to really see the benefit, we could later seed:

```text
10,000 products
100,000 products
1,000,000 products
```

and benchmark again. Then you'll see exactly when the index starts paying for itself.

So my recommendation is:

1. Benchmark `/products/:slug` now.
2. Add the unique index.
3. Benchmark again.
4. If improvement is tiny, that's expected with only a handful of rows.
5. Later build a product seeder and test at larger scale—that's where performance engineering gets really interesting.

<img width="1326" height="368" alt="image" src="https://github.com/user-attachments/assets/7deaedfa-42c4-41a6-825f-7023f8bafa54" />
This means you **already have the index**. 🎉

Your query returned:

```text id="1q63pl"
products_pkey
CREATE UNIQUE INDEX products_pkey
ON products(id)
```

That's your primary key index.

And:

```text id="1b4bdm"
products_slug_key
CREATE UNIQUE INDEX products_slug_key
ON products(slug)
```

That's exactly the index I was about to tell you to create.

---

In PostgreSQL, this usually happens because somewhere in your schema you probably have:

```sql id="8r8nmb"
slug TEXT UNIQUE NOT NULL
```

or

```sql id="1i9vxy"
UNIQUE(slug)
```

When PostgreSQL sees a UNIQUE constraint, it automatically creates a unique index.

So:

```text id="6azev4"
UNIQUE constraint
        ↓
Automatic index
        ↓
products_slug_key
```

---

This means:

```text id="2ek2om"
✓ slug lookup already optimized
✓ uniqueness already enforced
✓ no migration needed
```

Do **not** create another slug index.

If you run:

```sql id="d11z4f"
CREATE UNIQUE INDEX idx_products_slug
ON products(slug);
```

Postgres will either reject it or you'll end up with duplicate indexes wasting space.

---

The interesting lesson here is:

You just discovered something senior engineers do all the time:

```text id="ym5ts4"
Don't assume.
Measure.
Inspect.
Verify.
```

You thought:

```text id="nkmp2i"
Maybe I need an index.
```

Then checked:

```text id="rfckw6"
pg_indexes
```

and found:

```text id="bylkrm"
Index already exists.
```

That's exactly the right workflow.

---

Given what we've learned:

```text id="5u5a6k"
GET /products
    already optimized by cache

GET /products/:slug
    already indexed
```

The next interesting bottleneck is probably:

```text id="n9vscs"
POST /orders
```

because that still does:

```text id="4npgu0"
DB write
transaction
order_items insert
order insert
payment flow
```

which is much closer to a real production workload.

So after committing the cache work, I'd probably benchmark and optimize the order creation path rather than chasing more indexes on products.


Next, commit the cache work first:

```bash
cd ~/Documents/charmaine-cat-studio
git add README.md apps/api/src/main.rs
git commit -m "Add in-memory cache for product list endpoint"
git push
```

Then I’d move to **POST /orders benchmarking**.

Why: `GET /products` is now optimized. `products.slug` already has an index. The next real backend bottleneck is order creation because it writes to DB.

Next experiment:

```text
Benchmark POST /orders
↓
Find bottleneck
↓
Optimize transaction / inserts / indexes
↓
Compare
```

First get a real product id:

```bash
curl http://localhost:8080/products | jq '.[0].id'
```

Then benchmark lightly, because it creates real orders:

```bash
cd ~/Documents/catbench

./catbench run \
  --url http://localhost:8080/orders \
  --method POST \
  --duration 10s \
  --concurrency 10 \
  --header "Content-Type: application/json" \
  --body '{"items":[{"product_id":"REAL_PRODUCT_ID","quantity":1}]}' \
  --save results/orders-before-optimization.json
```

After that we inspect DB/order code and optimize.
