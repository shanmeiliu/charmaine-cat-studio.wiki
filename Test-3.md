```sql
EXPLAIN ANALYZE
SELECT *
FROM orders
ORDER BY created_at DESC
LIMIT 100;
```
<img width="1414" height="694" alt="image" src="https://github.com/user-attachments/assets/577def1f-5b3e-4a2c-8fa0-e505fc41ad2d" />


Perfect. This is exactly what I expected.

Your query plan says:

```text
Seq Scan on orders
  rows=28836

Sort Key: created_at DESC

Execution Time: 12.620 ms
```

Translated into English:

```text
1. Read ALL 28,836 orders
2. Sort ALL 28,836 orders
3. Return top 100
```

That's why you see:

```text
Seq Scan on orders
Sort
```

instead of:

```text
Index Scan using idx_orders_created_at
```

---

### What this tells us

Current complexity is roughly:

```text
O(N)
read all rows

+
O(N log N)
sort all rows
```

Every time somebody opens the admin orders page.

With:

```text
28k orders -> 12.6 ms
```

not terrible.

But imagine:

```text
280k orders
2.8M orders
28M orders
```

This query gets progressively more expensive.

---

## Next experiment

Create the index:

```sql
CREATE INDEX idx_orders_created_at
ON orders(created_at DESC);
```

Then rerun:

```sql
EXPLAIN ANALYZE
SELECT *
FROM orders
ORDER BY created_at DESC
LIMIT 100;
```

---

### What I expect after

Something like:

```text
Limit

-> Index Scan using idx_orders_created_at
```

instead of:

```text
Seq Scan
Sort
```

Execution time may drop from:

```text
12.6 ms
```

to perhaps:

```text
0.5-2 ms
```

depending on your machine.

---

### Why this is valuable

This is one of the classic interview questions:

> Why did adding an index improve performance?

Your answer becomes:

```text
Before:
- PostgreSQL scanned 28k rows
- PostgreSQL sorted 28k rows
- Returned 100 rows

After:
- PostgreSQL walked the B-tree index already ordered by created_at
- Read only the first 100 entries
- Returned immediately

Result:
- Removed full table scan
- Removed sort operation
- Reduced execution time significantly
```

That's exactly the kind of explanation senior backend engineers give.

---

### Even more interesting

After creating the index, run:

```sql
EXPLAIN ANALYZE
SELECT *
FROM orders
WHERE status='pending'
ORDER BY created_at DESC
LIMIT 100;
```

I suspect that query will still do:

```text
Seq Scan
Filter
Sort
```

because there is no index on `status`.

Then you start learning about:

```sql
CREATE INDEX idx_orders_status_created_at
ON orders(status, created_at DESC);
```

which is where database tuning gets really fun.

So my recommendation:

1. Create `idx_orders_created_at`
2. Rerun EXPLAIN ANALYZE
3. Show me the new query plan

I expect we'll see PostgreSQL switch from a sequential scan to an index scan. That is your first measurable database optimization on Charmaine Cat Studio. 🚀

<img width="1712" height="572" alt="image" src="https://github.com/user-attachments/assets/892588cf-057b-48cb-93aa-65922c39ffab" />
Perfect. This is a real DB optimization win.

Before index:

```text
Seq Scan + Sort
Execution Time: 12.620 ms
```

After index:

```text
Index Scan using idx_orders_created_at
Execution Time: 0.446 ms
```

That is about:

```text
~28x faster
```

PostgreSQL now reads the B-tree index in `created_at DESC` order and stops after 100 rows, instead of scanning and sorting all 28,836 orders.

I would save this SQL as a migration/script:

```sql
CREATE INDEX IF NOT EXISTS idx_orders_created_at
ON orders(created_at DESC);
```

Next, benchmark the actual endpoint:

```bash
cd ~/Documents/catbench

./catbench run \
  --url http://localhost:8080/admin/orders \
  --duration 10s \
  --concurrency 20 \
  --save results/admin-orders-after-index.json
```

If you have an old before-index result, compare it. If not, this still becomes your new baseline.
