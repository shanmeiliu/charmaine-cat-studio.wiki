For a project you want to treat like a production system and learn senior-engineer practices from, I would **not** put random SQL files under `apps/api/sql`.

I'd recommend creating a proper migrations folder.

For example:

```text
charmaine-cat-studio/
├── apps/
│   ├── api/
│   └── storefront/
├── migrations/
│   ├── 0001_initial_schema.sql
│   ├── 0002_paypal_support.sql
│   └── 0003_orders_created_at_index.sql
└── README.md
```

Then:

```sql
-- migrations/0003_orders_created_at_index.sql

CREATE INDEX IF NOT EXISTS idx_orders_created_at
ON orders(created_at DESC);
```

Why?

Because six months from now you'll want to know:

```text
When was this index added?
Why was it added?
Which environments should have it?
```

A migration file answers all of those questions.

---

If you don't yet have migrations in the project, this is actually a good opportunity to start.

Your next migration might be:

```text
0004_order_status_index.sql
0005_product_category_index.sql
0006_add_inventory_table.sql
```

which starts looking like a real production backend.

---

For now I'd create:

```text
charmaine-cat-studio/migrations/0003_orders_created_at_index.sql
```

commit it, and add a note to the README:

```text
Performance optimization:
Added idx_orders_created_at after benchmarking 28k+ orders.
Reduced admin orders query from ~12.6ms to ~0.45ms.
```

That gives you both the code change and the performance evidence behind it.

One thing I'd eventually ask Codex to build is a simple migration runner so the project can do:

```bash
cargo run -- migrate
```

and apply everything under `migrations/` automatically. That's another very common senior/backend engineering pattern.

I’d work on **migration management** next.

You already started doing production-style DB changes:

```text
idx_orders_created_at
```

But right now it was manually run in pgAdmin. The next senior-engineer step is making DB changes reproducible.

Build:

```text
migrations/
  0001_initial_schema.sql
  0002_orders_created_at_index.sql
```

and a simple command:

```bash
cargo run -- migrate
```

Why this is the best next step:

```text
Local DB
Dev DB
Future deployed DB
```

all need the same schema. Manual pgAdmin changes do not scale.

After that, continue with:

```text
1. Migration runner
2. POST /orders code review and optimization
3. Realistic order data seeder
4. Admin order filtering by status
5. Composite index experiment with realistic data
```

So next feature: **migration runner + migrations table**.

Correct. In your current implementation, it is essentially **idempotent**.

When you ran:

```text id="g0p8lu"
[migrate] applied 0001_initial_schema.sql
[migrate] applied 0002_orders_created_at_index.sql
[migrate] applied 0003_orders_created_at_index.sql
```

the runner also inserted records into:

```sql id="j9o9p0"
schema_migrations
```

If you run again:

```bash id="h3w4zs"
cargo run -- migrate
```

you should see something like:

```text id="n7b76i"
[migrate] skipped 0001_initial_schema.sql
[migrate] skipped 0002_orders_created_at_index.sql
[migrate] skipped 0003_orders_created_at_index.sql
[migrate] done
```

because they are already recorded.

---

You can verify:

```sql id="nnc4qr"
SELECT *
FROM schema_migrations
ORDER BY version;
```

You should see:

```text id="qoz9wz"
0001_initial_schema.sql
0002_orders_created_at_index.sql
0003_orders_created_at_index.sql
```

---

One thing I noticed:

```text id="nqwjkj"
0002_orders_created_at_index.sql
0003_orders_created_at_index.sql
```

appear to both be related to the same index.

I'd check the contents:

```bash id="0y9a5w"
cat ../../migrations/0002_orders_created_at_index.sql
cat ../../migrations/0003_orders_created_at_index.sql
```

If both contain:

```sql id="gpkecf"
CREATE INDEX IF NOT EXISTS idx_orders_created_at
ON orders(created_at DESC);
```

that's not harmful because of:

```sql id="9z5ahf"
IF NOT EXISTS
```

but it means you accidentally created two migrations for the same change.

In a real project I'd probably:

```text id="k89b44"
keep 0003
delete 0002
```

or vice versa before anyone else uses the repo.

---

The biggest win is that from now on when you add something like:

```sql id="zzm0pm"
CREATE INDEX idx_orders_status_created_at
ON orders(status, created_at DESC);
```

you create:

```text id="1vprb4"
migrations/0004_orders_status_created_at_index.sql
```

commit it, and every environment can run:

```bash id="03b14m"
cargo run -- migrate
```

to get the same schema.

That's a very common production pattern and a good step toward treating Charmaine Cat Studio like a real backend system rather than a demo project.

I would actually split this into two commits because they represent two different engineering improvements.

### Charmaine Cat Studio

```bash
git commit -m "Add SQL migration runner"
```

This commit includes:

```text
✓ migrations/ folder
✓ schema_migrations table
✓ cargo run -- migrate
✓ migration tracking
✓ transactional migration execution
✓ migration documentation
```

---

### Earlier performance work

If not already committed:

```bash
git commit -m "Add product cache and orders created_at index"
```

This commit includes:

```text
✓ Product list in-memory cache
✓ Cache invalidation
✓ Performance benchmarking
✓ idx_orders_created_at migration
```

---

For an interviewer, these are actually two separate stories:

### Story 1: Performance

```text
Improved product endpoint throughput from ~6.5k RPS
to ~30.6k RPS using an in-memory cache.

Analyzed PostgreSQL query plans using EXPLAIN ANALYZE
and reduced admin order query execution time from
12.6ms to 0.45ms by adding a created_at index.
```

### Story 2: Reliability

```text
Built a lightweight migration framework for a Rust/Axum
application.

Added versioned SQL migrations, schema tracking,
transactional execution, and repeatable database
deployment across environments.
```

---

After this commit, my next project would be:

```text
Catbench Distributed Load Generation
```

because then you'll be able to answer:

> "What happens when a single machine can't generate enough traffic?"

That's where things start getting really interesting:

```text
catbench agent
        ↓
multiple laptops / VMs
        ↓
coordinator
        ↓
aggregate metrics
        ↓
100k+ RPS testing
```

and it teaches networking, coordination, aggregation, and large-scale benchmarking. That's a very senior-engineer type project.
