This result is actually quite interesting.

```text id="n7jkdn"
POST /orders

RPS: 2882
p50: 3.26ms
p95: 3.95ms
p99: 6.92ms
```

Compared to:

```text id="12vq8u"
GET /products cached

RPS: 30639
p50: 1.43ms
```

You're about:

```text id="0cl1b6"
~10x slower
```

which is completely expected because:

```text id="efhyvb"
GET /products
  Memory
  ↓
  Return JSON

POST /orders
  DB read product
  ↓
  Calculate totals
  ↓
  Insert order
  ↓
  Insert order_items
  ↓
  Commit transaction
  ↓
  Return response
```

---

This is actually where the fun starts.

Before optimizing anything, I'd like to know where the time is going.

Can you show me the current Rust code for:

```text id="rz0qz0"
POST /orders handler
```

and

```text id="g7njrm"
create order SQL
```

or tell me which function handles order creation?

Because now we're moving from:

```text id="zcmb2r"
"Let's add cache"
```

to:

```text id="d06vvr"
"Let's profile the write path"
```

which is much more like real backend performance engineering.

My guess (without seeing the code) is one of:

```text id="zr14vr"
1. Multiple SQL queries per order

2. Transaction overhead

3. Product lookup every request

4. Connection pool size

5. INSERT order
   INSERT order_item
   SELECT product
```

If you show me the handler, we can identify the next optimization and then measure it with Catbench.

One thing I would **not** do yet:

```text id="m9hjxq"
Redis
Kafka
Background jobs
Microservices
```

because 2882 RPS on a write endpoint is already pretty decent for a single MacBook and a simple Rust service.

The next step is finding the highest-impact bottleneck in the order creation path and then doing another:

```text id="9o5tgo"
benchmark
↓
optimize
↓
compare
```

cycle.



The benchmark created approximately:

```text id="qny5zf"
28,829 orders
```

because:

```text id="ubfkw7"
Requests: 28829
Success: 28829
Errors: 0
```

and every successful `POST /orders` creates a new order.

---

Why don't you see them?

Most likely one of these:

### Possibility 1: Admin page is paginated

Your admin page might only show:

```text id="6az7s4"
latest 20
latest 50
latest 100
```

orders.

If that's the case, the old orders still exist in the database.

---

### Possibility 2: Sorted newest first

You just created:

```text id="4z9k6p"
28,829
```

new orders.

If the UI sorts:

```sql id="s9hdv8"
ORDER BY created_at DESC
```

then all your old orders have been pushed many pages down.

---

### Possibility 3: Query limit

Check your backend.

Look for something like:

```sql id="r2k0m6"
LIMIT 100
```

or

```sql id="gmjv1n"
LIMIT 50
```

in the admin orders query.

---

### Verify directly in PostgreSQL

Run:

```sql id="c4i7ls"
SELECT COUNT(*)
FROM orders;
```

I expect you'll see something like:

```text id="7jdrmn"
28900+
```

---

Also check:

```sql id="w4m34u"
SELECT status, COUNT(*)
FROM orders
GROUP BY status;
```

and:

```sql id="gxsg5e"
SELECT MIN(created_at),
       MAX(created_at)
FROM orders;
```

---

This is actually another lesson:

Load testing against a production-style endpoint can generate a lot of data.

Creating:

```text id="gdnzk5"
28k orders
```

during a benchmark is usually something you'd avoid in a real system.

Senior engineers often create:

```text id="z3j7d4"
benchmark endpoints
test databases
database reset scripts
```

so performance tests don't pollute business data.

---

I would actually add to your backlog:

```text id="sr20zm"
Catbench Scenario Mode

POST /orders benchmark

--cleanup
or
--dry-run
or
benchmark against a test database
```

For now, I'd run:

```sql id="n8jvde"
SELECT COUNT(*) FROM orders;
```

and tell me the number. My guess is you'll find all those orders are still there.
