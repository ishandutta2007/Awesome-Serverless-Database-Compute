# Awesome Serverless Database Compute

<p align="center">
  <img src="assets/banner.svg" alt="Awesome Serverless Database Compute Banner" width="100%">
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-✔-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Serverless-Database-Compute/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Serverless-Database-Compute?style=flat-square&color=yellow&logo=github" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Serverless-Database-Compute/forks"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Serverless-Database-Compute?style=flat-square&color=orange&logo=github" alt="GitHub Forks" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Serverless-Database-Compute/issues"><img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Serverless-Database-Compute?style=flat-square&color=red&logo=github" alt="GitHub Issues" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Serverless-Database-Compute/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Serverless-Database-Compute?style=flat-square&color=blue&logo=opensourceinitiative" alt="License" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

---

## 📊 Sector Overview & Market Dynamics

The **Serverless Database Compute** market is estimated at **$15–20B+ ARR (2024)** and growing at **~25–30% CAGR**, driven by cloud-native adoption, edge computing, and the shift to consumption-based pricing. The sector is **moderately concentrated** at the top: **MongoDB, AWS (DynamoDB/Aurora), and Microsoft (Cosmos DB)** capture the lion's share of enterprise spend, while a vibrant tier of well-funded challengers (Neon, PlanetScale, CockroachDB, TiDB, Turso, Upstash, Fauna) compete aggressively on developer experience, Postgres/MySQL compatibility, and edge-native architectures. Open-source foundations (Neon, TiDB, CockroachDB, libSQL, Vitess) ensure the layer remains portable and avoids full winner-take-all lock-in.

---

## ☁️ SaaS/Hosted Platforms

*Sorted by company valuation/revenue (descending). Pricing reflects **starting paid tier** (USD/month or per-unit). Free tier reflects **forever-free limits** (not trial).*

| Platform | Category | Pricing (Starting Paid Tier) | Free Tier Limits (Forever) | Company Size (Valuation/Revenue) | Key Features |
|----------|----------|------------------------------|----------------------------|----------------------------------|--------------|
| **Amazon DynamoDB** / **Aurora Serverless v2** | Key-Value / Document / Relational | DynamoDB On-Demand: $1.25M writes, $0.25M reads, $0.25/GB-mo<br>Aurora v2: $0.12/ACU-hr + $0.10/GB-mo | DynamoDB: 25 GB storage + 2.5M reads/writes/mo (AWS Free Tier)<br>Aurora v2: **No forever-free Serverless v2**; 30-day trial w/ $300 credit | **AWS Cloud: ~$100B+ ARR (2024)** | Massive scale, single-digit ms, global tables, IAM auth, Kinesis/Titan integration |
| **MongoDB Atlas (Serverless & Flex)** | Document | Serverless: $0.10M reads, $0.25M writes, $0.15/GB-mo<br>Flex: ~$25/mo (shared) | **No forever-free Serverless**; M0 Free Cluster: 512 MB shared (non-serverless)<br>30-day $300 credit trial | **MongoDB (MDB): ~$30B Market Cap, $1.6B+ ARR (FY2024)** | Native JSON, Atlas Search, Vector Search, Data Lake, Charts, multi-cloud |
| **CockroachDB Serverless** | Distributed SQL (PostgreSQL) | $0.06/RCU-hour (~$44/mo for sustained) | 10M RCUs/mo, 5 GB storage, 1 cluster (forever free) | **Cockroach Labs: ~$5B Valuation (2022 Series E), $100M+ ARR** | Multi-region survivability, strong consistency, auto-sharding, PostgreSQL wire |
| **TiDB Serverless (PingCAP)** | Distributed HTAP SQL (MySQL) | $0.03/CCU-hour (~$22/mo for sustained) | 25 CCU-hours/mo, 10 GB storage, 1 cluster (forever free) | **PingCAP: ~$2B+ Valuation (2021 Series D), $100M+ ARR** | HTAP (TiKV + TiFlash), vector search, MySQL compat, auto-scaling |
| **PlanetScale** | MySQL-compatible (Vitess) | Scaler: $39/mo + usage<br>Team: $299/mo | 5 GB storage, 1B row reads/mo, 10M row writes/mo, 1 DB, 3 branches (forever free) | **PlanetScale: ~$1.5B+ Valuation (2022 Series D), $50M+ ARR** | Non-blocking schema changes, branching, Deploy Requests, horizontal sharding |
| **Neon** | Serverless PostgreSQL | Launch: $19/mo + usage<br>Scale: $69/mo + usage | 0.5 GB storage, 1 project, 10 branches, 1 compute hr/mo (scale-to-zero) | **Neon: ~$1.5B+ Valuation (2023 Series B), $20M+ ARR** | Branch instantly, scale-to-zero, HTTP/WS drivers, PgVector, time travel |
| **Fauna** | Document-Relational (FQL/GraphQL) | Team: $25/mo + usage<br>Business: $100/mo + usage | 100K reads/day, 50K writes/day, 1 GB storage, 3 DBs (forever free) | **Fauna: ~$1B+ Valuation (2021 Series C), $30M+ ARR** | Global ACID, temporal queries, native GraphQL/FQL, region groups |
| **Upstash** | Redis / Vector / QStash (Messaging) | Redis: $0.50M commands<br>Vector: $0.15M dimensions<br>QStash: $0.50M messages | 10K commands/day (Redis), 10K ops/day (Vector), 10K msgs/day (QStash) forever | **Upstash: Seed/Series A (~$50–100M Valuation), <$10M ARR** | Edge-native, per-request pricing, Cloudflare Workers/Vercel/Netlify native |
| **Turso (libSQL)** | Edge SQLite | Starter: $29/mo<br>Scaler: $299/mo | 500 DBs, 1 GB total storage, 1B row reads/mo, 5 locations (forever free) | **Turso: Series A (~$100–200M Valuation), <$10M ARR** | Embedded replicas, multi-tenant, HTTP access, vector search, branching |
| **Amazon Aurora Serverless v2** | PostgreSQL/MySQL | $0.12/ACU-hour + $0.10/GB-mo | **No forever-free Serverless v2**; 750 hrs/mo db.t3.micro (provisioned)<br>30-day trial w/ $300 credit | **AWS Cloud: ~$100B+ ARR (2024)** | Fine-grained ACU scaling, PostgreSQL/MySQL compat, RDS ecosystem |

> **Note**: "Forever free" means the tier persists indefinitely without converting to paid. Trials (30–90 days with credits) are marked separately. Prices are **starting points**—actual cost depends on usage, regions, and features.

---

## 🔧 Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending). Each badge links to the repo's stargazers page.*

| Project | GitHub_Stars | Description |
|---------|-------|-------------|
| **[Supabase](https://github.com/supabase/supabase)** [![Stars](https://img.shields.io/github/stars/supabase/supabase?style=social)](https://github.com/supabase/supabase/stargazers) | 115,963 ⭐ | Open-source Firebase alternative: PostgreSQL + Supavisor (connection pooling) + PostgREST (instant REST/GraphQL) + Realtime + Auth + Storage + Edge Functions |
| **[TiDB](https://github.com/pingcap/tidb)** [![Stars](https://img.shields.io/github/stars/pingcap/tidb?style=social)](https://github.com/pingcap/tidb/stargazers) | 40,817 ⭐ | Distributed SQL & HTAP database: stateless TiDB compute nodes + TiKV (row) & TiFlash (columnar) storage; MySQL-compatible, vector search, auto-scaling |
| **[CockroachDB](https://github.com/cockroachdb/cockroach)** [![Stars](https://img.shields.io/github/stars/cockroachdb/cockroach?style=social)](https://github.com/cockroachdb/cockroach/stargazers) | 32,665 ⭐ | Cloud-native distributed SQL: strong consistency, automated shard rebalancing, multi-region survivability, PostgreSQL wire protocol |
| **[Dragonfly](https://github.com/dragonflydb/dragonfly)** [![Stars](https://img.shields.io/github/stars/dragonflydb/dragonfly?style=social)](https://github.com/dragonflydb/dragonfly/stargazers) | 32,087 ⭐ | Modern multi-threaded in-memory datastore (Redis/Memcached API); shard-per-core, high throughput, low memory overhead for serverless caching |
| **[Valkey](https://github.com/valkey-io/valkey)** [![Stars](https://img.shields.io/github/stars/valkey-io/valkey?style=social)](https://github.com/valkey-io/valkey/stargazers) | 28,095 ⭐ | Linux Foundation high-performance key-value datastore (Redis fork); widely deployed self-hosted alternative to Upstash/ElastiCache |
| **[Dolt](https://github.com/dolthub/dolt)** [![Stars](https://img.shields.io/github/stars/dolthub/dolt?style=social)](https://github.com/dolthub/dolt/stargazers) | 25,104 ⭐ | Git-for-Data SQL database (MySQL-compatible): copy-on-write branching, merging, diffing, cloning of database state |
| **[Neon](https://github.com/neondatabase/neon)** [![Stars](https://img.shields.io/github/stars/neondatabase/neon?style=social)](https://github.com/neondatabase/neon/stargazers) | 23,487 ⭐ | Serverless PostgreSQL in Rust: disaggregated compute (stateless) + Pageserver (multi-tenant storage) + Safekeeper (WAL); HTTP/WS drivers, branching |
| **[Vitess](https://github.com/vitessio/vitess)** [![Stars](https://img.shields.io/github/stars/vitessio/vitess?style=social)](https://github.com/vitessio/vitess/stargazers) | 21,448 ⭐ | CNCF-graduated MySQL clustering: horizontal scaling, VTGate query routing, connection pooling, powers PlanetScale |
| **[rqlite](https://github.com/rqlite/rqlite)** [![Stars](https://img.shields.io/github/stars/rqlite/rqlite?style=social)](https://github.com/rqlite/rqlite/stargazers) | 18,007 ⭐ | Lightweight distributed relational DB on SQLite + Raft; HTTP/JSON API, single binary, ideal for edge/serverless |
| **[libSQL](https://github.com/tursodatabase/libsql)** [![Stars](https://img.shields.io/github/stars/tursodatabase/libsql?style=social)](https://github.com/tursodatabase/libsql/stargazers) | 17,540 ⭐ | Open-contribution SQLite fork for serverless/edge: HTTP/WS transport, embedded replicas, native vector, branching (powers Turso) |
| **[ScyllaDB](https://github.com/scylladb/scylladb)** [![Stars](https://img.shields.io/github/stars/scylladb/scylladb?style=social)](https://github.com/scylladb/scylladb/stargazers) | 15,866 ⭐ | Ultra-low-latency NoSQL wide-column + DynamoDB-compatible (Alternator); C++ shard-per-core, high throughput |
| **[Litestream](https://github.com/benbjohnson/litestream)** [![Stars](https://img.shields.io/github/stars/benbjohnson/litestream?style=social)](https://github.com/benbjohnson/litestream/stargazers) | 14,880 ⭐ | Streaming SQLite replication to S3-compatible storage; enables stateless container deployments with durable SQLite |
| **[StarRocks](https://github.com/StarRocks/starrocks)** [![Stars](https://img.shields.io/github/stars/StarRocks/starrocks?style=social)](https://github.com/StarRocks/starrocks/stargazers) | 12,337 ⭐ | Cloud-native MPP analytical DB: stateless compute nodes (CN) + S3 object storage; MySQL-compatible, high concurrency |
| **[Garnet](https://github.com/microsoft/garnet)** [![Stars](https://img.shields.io/github/stars/microsoft/garnet?style=social)](https://github.com/microsoft/garnet/stargazers) | 12,118 ⭐ | Microsoft Research fast extensible cache-store: RESP protocol, tiered storage, high-concurrency throughput |
| **[FerretDB](https://github.com/FerretDB/FerretDB)** [![Stars](https://img.shields.io/github/stars/FerretDB/FerretDB?style=social)](https://github.com/FerretDB/FerretDB/stargazers) | 11,121 ⭐ | Stateless MongoDB-compatible wire proxy translating BSON ops onto PostgreSQL/SQLite storage |
| **[YugabyteDB](https://github.com/yugabyte/yugabyte-db)** [![Stars](https://img.shields.io/github/stars/yugabyte/yugabyte-db?style=social)](https://github.com/yugabyte/yugabyte-db/stargazers) | 10,690 ⭐ | Distributed SQL: PostgreSQL query layer + Raft-replicated DocDB storage; geo-distribution, xCluster replication |
| **[GreptimeDB](https://github.com/GreptimeTeam/greptimedb)** [![Stars](https://img.shields.io/github/stars/GreptimeTeam/greptimedb?style=social)](https://github.com/GreptimeTeam/greptimedb/stargazers) | 6,885 ⭐ | Cloud-native distributed time-series DB in Rust: S3-backed compute/storage separation, SQL + PromQL |
| **[LiteFS](https://github.com/superfly/litefs)** [![Stars](https://img.shields.io/github/stars/superfly/litefs?style=social)](https://github.com/superfly/litefs/stargazers) | 4,927 ⭐ | Fly.io distributed FS: transparently replicates SQLite across edge nodes via FUSE; primary-replica streaming |
| **[PgBouncer](https://github.com/pgbouncer/pgbouncer)** [![Stars](https://img.shields.io/github/stars/pgbouncer/pgbouncer?style=social)](https://github.com/pgbouncer/pgbouncer/stargazers) | 4,476 ⭐ | Industry-standard lightweight PostgreSQL connection pooler; essential for absorbing serverless function connection spikes |
| **[Odyssey](https://github.com/yandex/odyssey)** [![Stars](https://img.shields.io/github/stars/yandex/odyssey?style=social)](https://github.com/yandex/odyssey/stargazers) | 3,650 ⭐ | Scalable multi-threaded PostgreSQL pooler & router (Yandex); handles tens of thousands of transient connections |
| **[Nile](https://github.com/niledatabase/niledatabase)** [![Stars](https://img.shields.io/github/stars/niledatabase/niledatabase?style=social)](https://github.com/niledatabase/niledatabase/stargazers) | 1,090 ⭐ | Postgres multi-tenant extensions: horizontal sharding, tenant-isolated compute, virtual tenant DBs |

### 🧩 Additional Strong Open-Source Options

- **[PgCat](https://github.com/pgcat-dev/pgcat)** — Next-gen PostgreSQL pooler/proxy in Rust: transaction pooling, sharding, load balancing, failover
- **[ProxySQL](https://github.com/proxysql/proxysql)** — High-performance MySQL/MariaDB proxy: connection multiplexing, query caching, read/write splitting
- **[KEDA](https://github.com/kedacore/keda)** — Kubernetes Event-driven Autoscaling: scale self-hosted DB proxies/replicas/workers to zero based on connections/queue metrics
- **[SequoiaDB](https://github.com/SequoiaDB/SequoiaDB)** — Distributed NewSQL: multi-model (SQL/JSON), disaggregated storage-compute, HTAP
- **[MatrixOne](https://github.com/matrixorigin/matrixone)** — Cloud-native HTAP: shared storage (S3), stateless compute, MySQL-compatible
- **[RisingWave](https://github.com/risingwavelabs/risingwave)** — Distributed streaming database: PostgreSQL-compatible, materialized views, S3-backed storage

### 🛠️ Frameworks for Building Custom Systems

Combine these building blocks for a complete **open-source Serverless Database Compute stack**:

| Layer | Recommended Projects |
|-------|---------------------|
| **Disaggregated Storage & Branching** | Neon (PostgreSQL), libSQL / Litestream (SQLite edge) |
| **High-Concurrency Connection Pooling** | PgCat, Supavisor, Odyssey, PgBouncer |
| **In-Memory Caching** | Valkey, Dragonfly, Garnet |
| **Scale-to-Zero Container Autoscaling** | KEDA (HTTP, PostgreSQL, Redis scalers) |
| **Distributed SQL / HTAP** | TiDB, CockroachDB, YugabyteDB, StarRocks |
| **Edge SQLite Replication** | LiteFS, Litestream, rqlite, libSQL (sqld) |

---

## 🤝 How to Contribute

1. **Fork** the repo
2. **Add/edit entries** in `README.md` (follow existing table format)
3. **Include**: name, link, 1–2 sentence description, category (SaaS vs OSS), pricing/free-tier (for SaaS), GitHub_Stars (for OSS)
4. **Submit PR** with a short explanation

---

## 💖 Support

If you find this curated list useful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and sharing with your network
- 📢 **Sharing** on social media (tag [@ishandutta2007](https://github.com/ishandutta2007))
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this list updated and comprehensive!

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Serverless-Database-Compute&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Serverless-Database-Compute&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Serverless-Database-Compute&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Serverless-Database-Compute&type=date&legend=top-left)

---

## 📄 Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Pricing, free tiers, and valuations are **approximate** as of **December 2026** and may change.
- Always verify details on official vendor/project pages before making architectural decisions.
- Open-source Stars_Counts are fetched from GitHub API at time of update.

---

<p align="center">
  Made with ❤️ by <a href="https://github.com/ishandutta2007">ishandutta2007</a> and contributors
</p>
