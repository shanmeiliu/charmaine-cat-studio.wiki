Good catch. I actually **didn't intentionally change it** — I copied the existing code pattern from what I expected was already in your `main.rs`.

The interesting question is whether:

```rust
let db = PgPoolOptions::new()
    .max_connections(5)
    .connect(&database_url)
    .await
    .expect("failed to connect to database");
```

is still a good setting now that you're doing performance testing.

---

### What does `max_connections(5)` mean?

SQLx maintains a connection pool.

Without a pool:

```text
Request 1 -> Open TCP connection -> Query -> Close
Request 2 -> Open TCP connection -> Query -> Close
```

Very expensive.

With a pool:

```text
Connection 1
Connection 2
Connection 3
Connection 4
Connection 5

Requests borrow and return connections.
```

---

### Why 5 might be too small

Remember your benchmark:

```text
POST /orders

Concurrency: 10
RPS: ~2882
```

With:

```rust
max_connections(5)
```

only 5 requests can talk to Postgres simultaneously.

The other requests wait.

Conceptually:

```text
Request 1 -> DB
Request 2 -> DB
Request 3 -> DB
Request 4 -> DB
Request 5 -> DB

Request 6 -> waiting
Request 7 -> waiting
...
```

---

### How to see if it's a bottleneck

One of my favorite experiments for Catbench:

Current:

```rust
max_connections(5)
```

Benchmark:

```bash
./catbench run \
  --url http://localhost:8080/orders \
  --duration 10s \
  --concurrency 10
```

Save result.

Then try:

```rust
max_connections(20)
```

Run again.

Then:

```bash
./catbench compare ...
```

If RPS jumps noticeably:

```text
2882 -> 4000+
```

then pool size was limiting you.

If it barely changes:

```text
2882 -> 2920
```

then something else is the bottleneck.

---

### What would I use in production?

For your current project:

```rust
.max_connections(20)
```

is perfectly reasonable.

For a small service:

```text
10-25
```

is common.

For a larger service:

```text
50-100
```

can be common, depending on:

* PostgreSQL limits
* CPU count
* query complexity

---

### What would a senior engineer do?

Instead of hardcoding:

```rust
.max_connections(20)
```

make it configurable:

```rust
let max_connections: u32 = std::env::var("DB_MAX_CONNECTIONS")
    .unwrap_or_else(|_| "20".to_string())
    .parse()
    .expect("invalid DB_MAX_CONNECTIONS");

let db = PgPoolOptions::new()
    .max_connections(max_connections)
    .connect(&database_url)
    .await?;
```

Then:

```env
DB_MAX_CONNECTIONS=20
```

in `.env`.

---

### My recommendation

Before changing anything:

1. Commit the migration work.
2. Benchmark `/orders` with pool size 5.
3. Change to 20.
4. Benchmark again.
5. Use Catbench compare.

This is exactly the kind of experiment that teaches you how connection pools affect throughput, and it's much more valuable than guessing.

I wouldn't be surprised if **connection pooling is the next measurable optimization** you discover in Charmaine Cat Studio. 🚀


```bash
[charmaineliu:~/Documents/catbench]$ ./catbench run \                                                  (main✱) 
  --url http://localhost:8080/orders \
  --method POST \
  --duration 10s \
  --concurrency 10 \
  --header "Content-Type: application/json" \
  --body '{"items":[{"product_id":"8704b2c1-ca40-4dd6-a2e0-5445e3bad6e9","quantity":1}]}' \
  --save results/orders-dbpool20.json
Target: http://localhost:8080/orders
Method: POST

Requests:     31458
Concurrency:  10
Success:      31458
Errors:       0
Duration:     10.002004s
RPS:          3145.17

Latency:
p50:          2.866ms
p95:          4.087ms
p99:          8.332ms
max:          152.288ms

Status Codes:
200:          31458
```

```bash
[charmaineliu:~/Documents/catbench]$ ./catbench compare results/orders-dbpool5.json results/orders-dbpool20.json 
Catbench Compare

Target:
baseline:  http://localhost:8080/orders
candidate: http://localhost:8080/orders

RPS:
baseline:  2845.47
candidate: 3145.17
change:    +10.53%

Latency:
p50: baseline 3.28ms -> candidate 2.87ms (-12.68%)
p95: baseline 4.27ms -> candidate 4.09ms (-4.30%)
p99: baseline 8.03ms -> candidate 8.33ms (+3.80%)
max: baseline 71.77ms -> candidate 152.29ms (+112.19%)

Success:
baseline:  28463
candidate: 31458

Errors:
baseline:  0
candidate: 0
rate diff: +0.00 percentage points
```

This is a good experiment result.

```text
DB pool 5  → 2845 RPS
DB pool 20 → 3145 RPS
Change     → +10.5%
```

So yes, increasing the pool helped, but not dramatically. That means `max_connections(5)` was **somewhat limiting**, but not the main bottleneck.

The latency story:

```text
p50 improved: 3.28ms → 2.87ms
p95 improved slightly: 4.27ms → 4.09ms
p99 got slightly worse: 8.03ms → 8.33ms
max got worse, but max is noisy
```

I would keep the env-based pool size change, with default maybe `10` or `20`:

```rust
let db_max_connections: u32 = std::env::var("DB_MAX_CONNECTIONS")
    .unwrap_or_else(|_| "10".to_string())
    .parse()
    .expect("DB_MAX_CONNECTIONS must be a positive integer");
```

Then:

```rust
let db = PgPoolOptions::new()
    .max_connections(db_max_connections)
    .connect(&database_url)
    .await
    .expect("failed to connect to database");
```

And in `.env`:

```env
DB_MAX_CONNECTIONS=20
```

Commit message:

```bash
git commit -m "Make database pool size configurable"
```

Next optimization: your `POST /orders` handler fetches product data twice per item. That is likely worth fixing next.

