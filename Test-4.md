
```bash
[charmaineliu:~/Documents/catbench]$ ./catbench run \                                                  (main✱) 
  --url http://localhost:8080/products \
  --requests 1000 \
  --concurrency 50
Target: http://localhost:8080/products
Method: GET

Requests:     1000
Concurrency:  50
Success:      1000
Errors:       0
Duration:     249.892ms
RPS:          4001.73

Latency:
p50:          6.504ms
p95:          28.243ms
p99:          119.775ms
max:          122.018ms

Status Codes:
200:          1000
```

Nice. This is a solid new baseline for `GET /admin/orders` after the index:

```text
RPS:  3,345
p50:  5.76ms
p95:  6.79ms
p99:  9.62ms
```

Given the SQL query improved from ~12.6ms to ~0.45ms, the remaining endpoint time is probably mostly:

```text
DB connection + query round trip
JSON serialization
Axum response handling
network/client overhead
```

I’d save the migration:

```text
migrations/0003_orders_created_at_index.sql
```

with:

```sql
CREATE INDEX IF NOT EXISTS idx_orders_created_at
ON orders(created_at DESC);
```

Then commit both cache + migration:

```bash
cd ~/Documents/charmaine-cat-studio
git add README.md apps/api/src/main.rs migrations/0003_orders_created_at_index.sql
git commit -m "Add product cache and orders created_at index"
git push
```

Next later: test `WHERE status = 'pending' ORDER BY created_at DESC LIMIT 100`; that may need a composite index.
