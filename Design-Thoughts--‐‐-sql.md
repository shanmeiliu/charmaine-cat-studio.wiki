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
