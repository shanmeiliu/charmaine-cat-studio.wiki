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
