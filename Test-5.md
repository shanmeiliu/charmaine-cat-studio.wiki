Test the status-filter query in pgAdmin first:

```sql
EXPLAIN ANALYZE
SELECT *
FROM orders
WHERE status = 'pending'
ORDER BY created_at DESC
LIMIT 100;
```

Look for either:

```text
Seq Scan
Sort
```

or:

```text
Index Scan using idx_orders_created_at
Filter: status = 'pending'
```

If it still scans/filter too many rows, add composite index:

```sql
CREATE INDEX IF NOT EXISTS idx_orders_status_created_at
ON orders(status, created_at DESC);
```

Then rerun:

```sql
EXPLAIN ANALYZE
SELECT *
FROM orders
WHERE status = 'pending'
ORDER BY created_at DESC
LIMIT 100;
```

Expected good result:

```text
Index Scan using idx_orders_status_created_at
```

Then benchmark endpoint only if your API supports status filter, like:

```bash
./catbench run \
  --url "http://localhost:8080/admin/orders?status=pending" \
  --duration 10s \
  --concurrency 20
```

If your API does **not** support `?status=pending` yet, just test with `EXPLAIN ANALYZE` for now.
<img width="1710" height="488" alt="image" src="https://github.com/user-attachments/assets/9a805a12-347d-494d-bb03-f0f71ef17ffa" />

This is actually a really interesting result.

PostgreSQL is doing:

```text id="z1r7km"
Index Scan using idx_orders_created_at
Filter: status = 'pending'
Execution Time: 1.022 ms
```

Notice what's missing:

```text id="xigp3r"
Index Cond: status = 'pending'
```

Instead, it's:

```text id="9s9w7r"
Walk created_at index
↓
Check each row's status
↓
Return first 100 matching rows
```

So the database is using the `created_at` index for ordering, but not for filtering.

---

### Should you add a composite index?

For your current dataset:

```text id="6lyu2e"
Execution Time: 1.022 ms
```

No.

A common junior mistake is:

```text id="u4zt1m"
See query
↓
Add index
↓
Add index
↓
Add index
```

A common senior approach is:

```text id="74r0ys"
Measure
↓
Find actual bottleneck
↓
Add index only if justified
```

Right now:

```text id="eqq3xq"
1 ms query
```

is already excellent.

---

### When would I add it?

Suppose later you have:

```text id="m4a24s"
10 million orders
```

and:

```text id="r8z4wq"
90% completed
10% pending
```

Then PostgreSQL may need to walk a large portion of the `created_at` index before finding 100 pending rows.

At that point:

```sql id="7jhjf4"
CREATE INDEX idx_orders_status_created_at
ON orders(status, created_at DESC);
```

becomes valuable.

---

### Let's see if it would even help

Run:

```sql id="4w5t5x"
SELECT status, COUNT(*)
FROM orders
GROUP BY status;
```

I'm curious how many rows are:

```text id="drlz9n"
pending
paid
shipped
completed
cancelled
```

If almost all 28k rows are `pending`, then the composite index won't improve much because the filter is not selective.

If only a tiny percentage are pending, then the composite index becomes more attractive.

---

### What I would do next

You've now learned:

✅ Cache optimization
✅ Query plan analysis
✅ Index creation
✅ EXPLAIN ANALYZE
✅ Before/after benchmarking with Catbench

That's already a very strong backend performance exercise.

The next thing I'd investigate is not another index.

I'd look at:

```text id="wgmnxg"
POST /orders
```

because that's where real production systems spend money:

```text id="5x4b6k"
writes
transactions
locking
connection pools
concurrency
```

You already measured:

```text id="yr8kri"
~2882 RPS
```

for order creation.

I'd inspect the Rust order creation code next and see whether there are opportunities such as:

```text id="9x6wjm"
unnecessary queries
transaction scope
batch inserts
connection pool tuning
```

Those are the kinds of optimizations that teach much more than adding a fifth index to a table.
