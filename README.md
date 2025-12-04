# pgxshard

**pgx-native sharding for PostgreSQL in Go.**  
Route requests to the right shard (and schema) using **pgx/pgxpool**, with deterministic routing, safe SQL namespacing, and first-class multi-tenant patterns.

> Status: early-stage OSS. The API/design are intentionally small and composable.

---

## What is pgxshard?

`pgxshard` is a **client-side sharding runtime** for Go services that use PostgreSQL via **pgx**. Instead of “one big database,” you define a shard topology (nodes + shard placements), then:

- Pick a routing strategy (default: consistent hashing / minimal movement).
- Choose a schema model:
  - **tenant-per-schema** (multi-tenant SaaS)
  - **shard-per-schema** (fixed logical shards)
- Execute queries through a `Shard` handle that:
  - routes to the correct node (primary/replica)
  - applies the correct schema namespace
  - stays friendly to handwritten SQL *and* sqlc

---

## The value (why it exists)

- **Keep Postgres** (no distributed-SQL rewrite required).
- **Deterministic routing you can test** (golden mappings, stable behavior).
- **Minimal movement scaling** (add capacity without reshuffling everything).
- **Safer namespacing than `search_path` by default**
  - default SQL token rewriting (no session state)
  - optional tx-scoped `SET LOCAL search_path` if you prefer it
- **Practical for SaaS**:
  - isolate noisy tenants
  - scale horizontally without migrating to a new database product
  - support read replicas when you want them (opt-in)

---

## What pgxshard is *not*

- Not a distributed Postgres extension.
- Not a “single logical database” with cross-shard joins.
- Not a replacement for Postgres native partitioning.

pgxshard is best when **most queries are scoped to a single tenant/shard** and you can keep cross-tenant analytics elsewhere (warehouse/OLAP).

---

## Use cases

- **Multi-tenant SaaS**
  - tenant-per-schema
  - move large tenants to their own shard/node
- **Horizontal scaling of write-heavy domains**
  - shard-per-schema with fixed logical shards
- **Cost and blast-radius control**
  - keep small tenants bundled; isolate big tenants
- **Incremental scaling**
  - start simple, adopt overrides and moves later

---

## Core features (v0.x)

### Routing
- Consistent hashing / token-ring style routing (default)
- Fixed logical shards routing (optional)
- Directory overrides (key → shard placement)

### Namespace (schema mode first)
- `shard_0007` schemas (shard-per-schema)
- `tenant_acme` schemas (tenant-per-schema)
- Safe SQL namespacing via tokens:
  - `{{ns}}`
  - `{{table "users"}}` → `"schema"."users"`

### Read routing
- Default: **primary-only**
- Optional modes:
  - `prefer_replicas`
  - `replicas_only`

### Observability (lightweight)
- Hooks for route decisions + query timing with shard/node metadata  
  (you bring your own logger/tracer)

---

## Quickstart (conceptual)

### 1) Define topology (YAML)
```yaml
epoch: 1

routing:
  strategy: token_ring     # token_ring | fixed_shards
  fixed_shards:
    shard_count: 2048       # only for fixed_shards

namespace:
  mode: schema
  strategy: shard_schema    # shard_schema | tenant_schema
  shard_schema_prefix: shard_
  shard_schema_width: 4

read_routing: primary_only  # primary_only | prefer_replicas | replicas_only

nodes:
  node-a:
    primary_dsn: "postgres://..."
    replica_dsns: ["postgres://..."]
  node-b:
    primary_dsn: "postgres://..."

shards:
  - shard_id: 0
    node_id: node-a
    state: ACTIVE
  - shard_id: 1
    node_id: node-b
    state: ACTIVE

overrides:
  tenant_123:
    shard_id: 7


### 2) Use it in Go

```go
cluster, err := pgxshard.NewClusterFromConfig("pgxshard.yaml", pgxshard.ClusterOptions{
  // defaults recommended for OSS:
  // - KeyAny (string/int/uuid helpers)
  // - token_ring routing
  // - schema namespace mode + token SQL rewriting
})
if err != nil {
  log.Fatal(err)
}

sh := cluster.HandleForKey("tenant_123")

// SQL tokens make this schema-aware without relying on search_path:
row := sh.QueryRow(ctx, `SELECT id, email FROM {{table "users"}} WHERE id=$1`, userID)

var id int64
var email string
if err := row.Scan(&id, &email); err != nil {
  return err
}
```

---

## How this differs from Citus

**Citus** is a **PostgreSQL extension** that turns Postgres into a **distributed/sharded database** with a cluster architecture (coordinator + worker nodes) and features like distributed query planning and shard rebalancing.

`pgxshard` is **application-layer routing**:

* Your app routes each request to a shard/node and runs normal SQL there.
* Cross-shard joins/queries are not “magically” handled; you do fanout/aggregation at the application layer (or through analytics).
* You keep direct control over placement, isolation model (tenant vs shard schemas), and rollout behavior.

In short:

* Choose **Citus** when you want distributed Postgres (in-database sharding + distributed queries) and you’re comfortable operating a Citus cluster.
* Choose **pgxshard** when you want vanilla Postgres nodes (RDS/Aurora/Postgres-anywhere), with explicit routing and maximal control over tenancy and placement, at the cost of doing cross-shard work in your app.

---

## How this differs from AWS Aurora DSQL

**Amazon Aurora DSQL** is a **serverless distributed SQL database service** with PostgreSQL compatibility. It’s designed to provide distributed operation and a single-service abstraction where AWS manages the distributed database infrastructure and behaviors.

`pgxshard` is **not a database**:

* It doesn’t provide automatic sharding, replication, or distributed transactions for you.
* It’s a Go library that helps you build and operate shard topologies across regular Postgres nodes, and explicitly route requests to those nodes/schemas.

In short:

* Choose **Aurora DSQL** when you want AWS to handle the distributed database layer and you’re happy to adopt Aurora DSQL’s service model and distributed architecture characteristics.
* Choose **pgxshard** when you want to keep using standard Postgres deployments (and choose your own infrastructure/region strategy), with a lightweight, transparent sharding/routing layer in your application.

---

## Quick comparison: where pgxshard fits

### Client-side sharding libraries (Go)

* **pgxshard** (this project): pgx-native router + schema namespacing + operability roadmap.
* **ruizu/go-pgxshard**: small shard manager that returns the selected `pgxpool.Pool` and lets you provide custom shard indexing.

### Postgres-native scaling options

* **PostgreSQL declarative partitioning**: great for splitting one table into partitions within a single cluster, not a multi-node sharding solution.

### Distributed Postgres (extension)

* **Citus**: Postgres extension that distributes data and queries across a coordinator/worker cluster (sharding handled inside the database).

### Distributed SQL databases (managed products)

* **Aurora DSQL**: serverless distributed SQL service with Postgres compatibility and distributed architecture.
* **CockroachDB / YugabyteDB**: distributed SQL databases with Postgres compatibility to varying degrees.

---

## When to choose what

* Choose **pgxshard** if: you want to stay on Postgres, are OK with app-level routing, and most queries are tenant/scoped.
* Choose **Citus** if: you want distributed queries and sharding handled inside Postgres (extension-based distributed database).
* Choose **Aurora DSQL** if: you want AWS to run a distributed SQL service and you prefer a single-service abstraction rather than managing multiple Postgres nodes.

---

## Contributing

Planned docs include:

* requirements/design/roadmap
* config schema
* sqlc examples
* routing golden tests

PRs welcome once the initial v0.1 skeleton lands.
