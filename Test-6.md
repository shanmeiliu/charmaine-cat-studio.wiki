<img width="386" height="192" alt="image" src="https://github.com/user-attachments/assets/fef896eb-7244-4587-b260-264c9ec3768b" />

That explains why the composite index isn't helping much right now.

Your data distribution is:

```text id="p7b6wf"
pending    28,835
completed       1
```

So:

```sql id="5n6wtc"
WHERE status = 'pending'
```

matches essentially:

```text id="lxp7d7"
99.996%
```

of the table.

In database terms:

```text id="kl2w2f"
Very low selectivity
```

An index works best when it eliminates most rows.

For example:

```text id="wb1t2w"
pending     500
completed 15000
cancelled 10000
shipped    3000
```

Then:

```sql id="mfd98i"
WHERE status='pending'
```

would only touch a tiny subset of the table and the composite index would be very useful.

---

Right now PostgreSQL is basically thinking:

```text id="ehj7yh"
Almost every row is pending anyway.
I'll just walk the created_at index.
```

which is why you still get:

```text id="kh0hzq"
Execution Time: ~1ms
```

and that's already excellent.

---

This also reveals a design issue in the benchmark.

Your load test created:

```text id="5g0hjq"
28,835 pending orders
```

because every benchmark order stays pending forever.

A real store would have something more like:

```text id="zl3hsv"
paid
processing
shipped
completed
cancelled
refunded
```

over time.

---

This actually gives you a fantastic next project for learning system design:

### Add an order lifecycle

```text id="x42a0w"
pending
    ↓
paid
    ↓
shipped
    ↓
completed
```

Then run:

```sql id="wefr72"
SELECT status, COUNT(*)
FROM orders
GROUP BY status;
```

again after some simulated data.

Now you'll have realistic distributions.

---

Another fun thing would be a data seeder:

```text id="0q3myl"
seed 1M orders

70% completed
15% shipped
10% paid
5% pending
```

Then benchmark:

```sql id="7ojv0e"
WHERE status='pending'
ORDER BY created_at DESC
LIMIT 100
```

before and after the composite index.

That's exactly how performance engineers validate indexing strategies.

---

Given where you are now, my priority list would be:

```text id="j8e1ql"
1. Commit cache + created_at index

2. Add migration framework

3. Inspect POST /orders code path

4. Benchmark and optimize writes

5. Add realistic order lifecycle

6. Generate large datasets

7. Re-test indexing strategies
```

At this point you've already learned more about practical database performance than many CRUD projects ever expose. The jump from:

```text id="71n7c0"
12.6ms
```

to

```text id="6ppln9"
0.45ms
```

using `EXPLAIN ANALYZE` and a targeted index is exactly the kind of evidence-based optimization that interviewers like to hear about.
