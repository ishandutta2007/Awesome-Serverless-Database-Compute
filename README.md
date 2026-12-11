# Awesome-Serverless-Database-Compute

# Top Serverless Database Compute Ecosystem

**Curated List of SaaS/Hosted Platforms & Open-Source GitHub Projects**  
*Focused on Disaggregated Storage & Compute, Scale-to-Zero Databases, Database Branching, Distributed SQL, Edge Databases & Serverless Connection Pooling*  
**Last updated: December 2026**

This repository tracks notable **SaaS/hosted platforms** and **open-source projects** for **Serverless Database Compute**. These architectures separate stateless compute nodes from durable distributed storage—enabling instant auto-scaling, scale-to-zero hibernation, copy-on-write database branching, edge replication, and HTTP/WebSocket serverless driver connectivity.

**Examples** include MongoDB Serverless Instances, Neon, PlanetScale, Fauna, Amazon DynamoDB, Upstash, Turso, TiDB Serverless, CockroachDB Serverless, and Amazon Aurora Serverless (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for disaggregated storage-compute database engines, libSQL/SQLite edge replicas, distributed NewSQL/HTAP databases, serverless HTTP/JSON database proxies, and high-concurrency connection poolers — ideal for cloud architects, infrastructure engineers, and full-stack developers building elastic data layers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[MongoDB Atlas (Serverless & Flex Instances)](https://mongodb.com)**  
  Cloud document database offering automatic elastic scaling of compute and storage resources with pay-per-operation pricing and zero capacity pre-provisioning.

- **[Neon](https://neon.tech)**  
  Serverless PostgreSQL platform featuring separated storage and compute, scale-to-zero suspension, instant copy-on-write database branching, and HTTP/WebSocket drivers.

- **[PlanetScale](https://planetscale.com)**  
  Serverless-grade MySQL-compatible database platform powered by Vitess offering non-blocking schema changes, database branching, and horizontal sharding.

- **[Fauna](https://fauna.com)**  
  Distributed, serverless document-relational database providing globally replicated ACID transactions, native GraphQL/FQL APIs, and usage-based billing.

- **[Amazon DynamoDB](https://amazon.com)**  
  Fully managed serverless NoSQL key-value and document database delivering single-digit millisecond performance at virtually any scale with on-demand capacity.

- **[Upstash](https://upstash.com)**  
  Serverless data platform providing per-request priced Redis, Vector, and QStash messaging accessible over REST/HTTP for Cloudflare Workers and edge runtimes.

- **[Turso](https://turso.tech)**  
  Edge-hosted distributed SQLite platform built on open-source libSQL enabling microsecond embedded replicas, database-per-tenant multitenancy, and HTTP access.

- **[TiDB Serverless (PingCAP)](https://pingcap.com)**  
  Cloud-native, MySQL-compatible distributed HTAP database with elastic compute scaling, instant branching, and built-in vector search.

- **[CockroachDB Serverless](https://cockroachlabs.com)**  
  Cloud-native distributed SQL database offering automatic elastic scaling, multi-region survivability, and PostgreSQL wire compatibility with consumption-based pricing.

- **[Amazon Aurora Serverless v2](https://amazon.com)**  
  On-demand, autoscaling configuration for Amazon Aurora (PostgreSQL and MySQL) that scales compute capacity instantaneously in fine-grained ACU increments.

## Open-Source GitHub Projects

- **[Neon (`neondatabase/neon`)](https://github.com)**  
  Open-source serverless PostgreSQL engine written in Rust separating compute nodes from a custom multi-tenant Pageserver and Safekeeper WAL storage layer.

- **[Vitess](https://github.com)**  
  CNCF graduated database clustering system for horizontal scaling of MySQL (powering PlanetScale) with stateless VTGate query routing and connection pooling.

- **[libSQL (`tursodatabase/libsql`)](https://github.com)**  
  Open-source, open-contribution fork of SQLite engineered for serverless and edge compute with HTTP/WebSocket transport, embedded replicas, and native vector support.

- **[Sqld (Turso Server)](https://github.com)**  
  Server-mode daemon for libSQL exposing SQLite over HTTP and WebSockets with primary-replica streaming, enabling self-hosted serverless edge databases.

- **[TiDB (`pingcap/tidb`)](https://github.com)**  
  Open-source distributed SQL and HTAP database featuring decoupled stateless TiDB SQL compute nodes and distributed TiKV/TiFlash storage engines.

- **[CockroachDB (`cockroachdb/cockroach`)](https://github.com)**  
  Open-source, cloud-native distributed SQL database engineered for horizontal scalability, strong consistency, and automated shard rebalancing.

- **[YugabyteDB](https://github.com)**  
  High-performance open-source distributed SQL database combining PostgreSQL query layer compatibility with a Raft-replicated DocDB storage engine.

- **[Supabase (Supavisor & PostgREST)](https://github.com)**  
  Open-source Firebase alternative providing cloud-native PostgreSQL with Supavisor connection pooling and instant REST/GraphQL APIs for serverless functions.

- **[Litestream](https://github.com)**  
  Open-source streaming replication tool for SQLite that continuously streams WAL changes to S3-compatible object storage for stateless container deployments.

- **[LiteFS](https://github.com)**  
  Distributed file system by Fly.io that transparently replicates SQLite databases across globally distributed edge compute nodes via FUSE.

- **[rqlite](https://github.com)**  
  Lightweight, open-source distributed relational database built on SQLite and Raft consensus with an HTTP/JSON API suited for serverless apps.

- **[Dolt](https://github.com)**  
  Open-source Git-for-Data SQL database (MySQL-compatible) supporting copy-on-write branching, merging, diffing, and cloning of database state.

- **[PgBouncer](https://github.com)**  
  Lightweight, industry-standard open-source connection pooler for PostgreSQL essential for absorbing connection spikes from ephemeral serverless functions.

- **[PgCat](https://github.com)**  
  Next-generation open-source PostgreSQL pooler and proxy written in Rust supporting transaction pooling, sharding, load balancing, and failover.

- **[Odyssey (Yandex)](https://github.com)**  
  Scalable, multi-threaded open-source PostgreSQL connection pooler and request router built to handle tens of thousands of transient serverless connections.

- **[ProxySQL](https://github.com)**  
  High-performance, protocol-aware open-source proxy for MySQL/MariaDB offering connection multiplexing, query caching, and read/write splitting.

- **[Dragonfly](https://github.com)**  
  Modern, multi-threaded open-source in-memory datastore (Redis/Memcached compatible) delivering high throughput and low memory overhead for serverless caching.

- **[Valkey](https://github.com)**  
  Linux Foundation open-source high-performance key-value datastore (fork of Redis) widely deployed as a self-hosted alternative to Upstash/ElastiCache.

- **[Garnet (Microsoft Research)](https://github.com)**  
  Fast, extensible open-source remote cache-store from Microsoft Research supporting the RESP protocol with tiered storage and high-concurrency throughput.

- **[ScyllaDB](https://github.com)**  
  Ultra-low-latency open-source NoSQL wide-column and DynamoDB-API-compatible (Alternator) database written in C++ with shard-per-core architecture.

### Additional Strong Open-Source Options

- **[FerretDB](https://github.com)** for an open-source stateless MongoDB-compatible wire proxy translating BSON operations onto PostgreSQL/SQLite storage.
- **[GreptimeDB](https://github.com)** for a cloud-native, distributed open-source time-series database built in Rust with S3-backed separation of compute and storage.
- **[StarRocks](https://github.com)** for a cloud-native MPP analytical database separating stateless compute nodes (CN) from S3 object storage.
- **[Nile (`niledatabase/niledatabase` / Postgres Multi-Tenant Extensions)](https://github.com)** for Citus open-source PostgreSQL extension enabling horizontal sharding and tenant-isolated compute scaling.
- **[KEDA (Kubernetes Event-driven Autoscaling)](https://github.com)** for scaling self-hosted stateless database proxies, read replicas, and workers down to zero based on connection or queue metrics.

**Frameworks for building custom systems**: Combine **Neon** (disaggregated PostgreSQL storage & branching) or **libSQL / Litestream** (edge SQLite replication), **PgCat** or **Supavisor** (high-concurrency serverless connection pooling), **Valkey** (in-memory key-value caching), and **KEDA** (scale-to-zero container autoscaling) for a complete open-source Serverless Database Compute stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
