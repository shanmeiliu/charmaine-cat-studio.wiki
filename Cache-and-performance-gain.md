This is actually a fantastic result. 🎉

You just completed your first real performance optimization cycle.

### Before Cache

```text id="2ijqph"
RPS:   6,581
p50:   7.17ms
p95:   9.88ms
p99:  14.68ms
```

### After Cache

```text id="55iw85"
RPS:  30,639
p50:   1.43ms
p95:   2.68ms
p99:   4.66ms
```

### Improvement

```text id="r7mjjx"
RPS:  +365%

p50:  -80%
p95:  -73%
p99:  -68%
```

That's a very substantial improvement.

---

### Why did this happen?

Before:

```text id="4rjx4m"
Request
  ↓
Postgres query
  ↓
Deserialize rows
  ↓
JSON serialization
  ↓
Response
```

After:

```text id="8ws92u"
Request
  ↓
RwLock read
  ↓
Clone Vec<Product>
  ↓
JSON serialization
  ↓
Response
```

You completely removed Postgres from the hot path.

---

### The max latency got worse

This is interesting:

```text id="ghrw9n"
max:
62ms -> 212ms
```

I would not worry about it.

You processed:

```text id="gr4qg7"
65k requests
vs
306k requests
```

At 306k requests you are much more likely to see:

```text id="f7hrw6"
OS scheduling
GC-like pauses
memory allocation spikes
CPU contention
background tasks
```

That's exactly why p95 and p99 matter more than max.

---

### This is resume-worthy

You can now legitimately say:

```text id="1c4xwe"
Designed and benchmarked an in-memory cache layer
for a Rust/Axum e-commerce API.

Improved throughput by 4.6x
(6.5k → 30.6k requests/sec)

Reduced p95 latency by 73%
and p99 latency by 68%.
```

That is much stronger than:

```text id="mvvwh8"
Added cache.
```

---

### What I would do next

Now that Catbench is paying off, the next optimization I'd target is:

```text id="09f4l7"
GET /products/:slug
```

Currently it still hits Postgres every request.

You have two interesting options:

#### Option A: Cache by slug

```text id="2j0fhh"
HashMap<String, Product>
```

and invalidate when product changes.

#### Option B: Add DB index

Check if:

```sql id="0zffuk"
slug
```

is indexed.

If not:

```sql id="6o6xma"
CREATE UNIQUE INDEX idx_products_slug
ON products(slug);
```

Then benchmark again.

---

### What I would NOT do yet

Skip:

```text id="j7nkpo"
Redis
Distributed cache
Kubernetes tuning
Multi-instance
CDN
```

because you're still learning single-instance optimization.

The order I'd follow is:

```text id="1v52ca"
✓ Catbench
✓ Compare
✓ Duration mode
✓ Product list cache

Next:

1. DB indexes
2. SQLx pool tuning
3. Product detail cache
4. Metrics endpoint
5. Request tracing
6. Distributed load generation
```

At this point I would definitely commit:

```bash id="cv1wpk"
git add .
git commit -m "Add in-memory cache for product list endpoint"
git push
```

and save the benchmark results forever. Those before/after JSON files are now part of your project's engineering history.

