# Ayush Kulshreshtha

**Java backend and distributed systems. Contributor to Apache Camel, Apache Pulsar and Spring AI.**

B.Tech CSE student at SRM Institute of Science and Technology (2025–2029), CGPA 9.1 / 10.<br>
Open to remote internships and jobs.

<p>
  <a href="https://www.linkedin.com/in/ayush-kulshreshtha-dev"><img src="assets/btn-linkedin.svg" alt="LinkedIn" height="34"></a>
  <a href="mailto:ayushkulshreshtha37@gmail.com"><img src="assets/btn-email.svg" alt="Email" height="34"></a>
  <a href="https://github.com/search?q=author%3AAyush0612005+is%3Apr+is%3Amerged+-user%3AAyush0612005&type=pullrequests"><img src="assets/btn-prs.svg" alt="30 merged pull requests" height="34"></a>
</p>

[Open source](#open-source) · [Projects](#featured-projects) · [Tech stack](#tech-stack) · [Recognition](#recognition) · [Contact](#contact)

I build backend systems in Java and Spring Boot, and I care about what makes them hold up in production:
tests against real infrastructure, measured results, cost control and observability.

- **Upstream:** bug fixes, performance work and features in Apache Camel, Apache Pulsar, OpenTelemetry, Spring AI and Keycloak
- **Own work:** a Raft-based replicated key-value store written from scratch, a RAG service for Java codebases, and a multi-tenant SaaS on Kafka

## Open source

**30 merged pull requests across 9 repositories**, 26 of them at the Apache Software Foundation. Changes in
behaviour ship with tests and an upgrade-guide entry.

| Project | Merged | Highlights |
|---|:---:|---|
| [Apache Camel](https://github.com/apache/camel) | [18](https://github.com/apache/camel/pulls?q=is%3Apr+author%3AAyush0612005+is%3Amerged) | Fixed a quadratic slowdown in route management · TLS host name verification · MongoDB key-value repository · Pulsar 5 client |
| Apache Pulsar ([pulsar](https://github.com/apache/pulsar), [pulsar-connectors](https://github.com/apache/pulsar-connectors)) | [6](https://github.com/search?q=author%3AAyush0612005+is%3Apr+is%3Amerged+repo%3Aapache%2Fpulsar+repo%3Aapache%2Fpulsar-connectors&type=pullrequests) | Debezium 3.7.1 upgrade · JDBC sink batch-failure handling · Redis sink tests on Testcontainers · Admin client download leak fix |
| [OpenTelemetry Java Instrumentation](https://github.com/open-telemetry/opentelemetry-java-instrumentation) | [1](https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/20442) | `getSpanContext()` on bridged spans: **~135 ns → 1 ns** |
| [Spring AI](https://github.com/spring-projects/spring-ai) | [1](https://github.com/spring-projects/spring-ai/pull/7350) | Bulk upserts for the MongoDB Atlas vector store, **15–22× faster** |
| [Apache SkyWalking Java agent](https://github.com/apache/skywalking-java) | [1](https://github.com/apache/skywalking-java/pull/832) | HttpClient 5.x plugin no longer stops the caller's active span (agent 9.8.0) |
| [Keycloak](https://github.com/keycloak/keycloak) | [1](https://github.com/keycloak/keycloak/pull/53517) | Fixed HTTP 500 on permissions that use a time-based policy |
| [Apache ShardingSphere](https://github.com/apache/shardingsphere) | [1](https://github.com/apache/shardingsphere/pull/40494) | Firebird proxy reads string literals in alternative quotes |
| [Spring Lens](https://github.com/sdlc-pro/spring-lens) | [1](https://github.com/sdlc-pro/spring-lens/pull/312) | Bean proxy details in the Bean Explorer |

**Design:** [PIP-503](https://github.com/apache/pulsar/pull/27647), topic-scoped subscription permissions for Apache Pulsar,
approved by maintainers and in the vote. &nbsp;**In review:** [Eclipse Vert.x #6531](https://github.com/eclipse-vertx/vert.x/pull/6531).

<details>
<summary><b>Show all 18 Apache Camel pull requests</b></summary>
<br>

| PR | Issue | What changed | Release |
|---|---|---|---|
| [#30255](https://github.com/apache/camel/pull/30255) | [CAMEL-26893](https://issues.apache.org/jira/browse/CAMEL-26893) | Adding routes with explicit ids no longer slows down quadratically | 4.24.0 |
| [#30276](https://github.com/apache/camel/pull/30276) | [CAMEL-27094](https://issues.apache.org/jira/browse/CAMEL-27094) | `removeAllRoutes()` made linear with reference-counted endpoints | 4.24.0 |
| [#30509](https://github.com/apache/camel/pull/30509) | [CAMEL-27235](https://issues.apache.org/jira/browse/CAMEL-27235) | A form field without `=` no longer fails with HTTP 500; RFC 9110 header-name checks | 4.24.0 |
| [#30514](https://github.com/apache/camel/pull/30514) | [CAMEL-27194](https://issues.apache.org/jira/browse/CAMEL-27194) | MongoDB update and aggregate read `byte[]` JSON bodies: a 2-stage pipeline had become 39 | 4.24.0 |
| [#30916](https://github.com/apache/camel/pull/30916) | [CAMEL-27310](https://issues.apache.org/jira/browse/CAMEL-27310) | camel-undertow and camel-vertx-http skip invalid HTTP header names | 4.24.0 |
| [#30917](https://github.com/apache/camel/pull/30917) | [CAMEL-27327](https://issues.apache.org/jira/browse/CAMEL-27327) | MongoDB reads list bodies from streams, stream caches and files | 4.24.0 |
| [#31040](https://github.com/apache/camel/pull/31040) | [CAMEL-27702](https://issues.apache.org/jira/browse/CAMEL-27702) | camel-ssh timeouts take effect; clear errors instead of NullPointerExceptions | 4.24.0 |
| [#31066](https://github.com/apache/camel/pull/31066) | [CAMEL-25650](https://issues.apache.org/jira/browse/CAMEL-25650) | TLS host name verification for SSL client parameters | 4.25.0 |
| [#31220](https://github.com/apache/camel/pull/31220) | [CAMEL-28012](https://issues.apache.org/jira/browse/CAMEL-28012) | The same setting in Camel Main and Spring XML | 4.25.0 |
| [#31221](https://github.com/apache/camel/pull/31221) | [CAMEL-28013](https://issues.apache.org/jira/browse/CAMEL-28013) | The same setting for the Netty and Netty HTTP clients | 4.25.0 |
| [#31340](https://github.com/apache/camel/pull/31340) | [CAMEL-27937](https://issues.apache.org/jira/browse/CAMEL-27937) | Five MongoDB fixes, such as a tailable consumer that re-read the whole collection | 4.25.0 |
| [#31341](https://github.com/apache/camel/pull/31341) | [CAMEL-27940](https://issues.apache.org/jira/browse/CAMEL-27940) | Four Pulsar fixes, such as a leaked `PulsarClient` and a wrong batch size | 4.25.0 |
| [#31697](https://github.com/apache/camel/pull/31697) | [CAMEL-28273](https://issues.apache.org/jira/browse/CAMEL-28273) | Indexes of a dynamic MongoDB collection created once, not on every message | 4.25.0 |
| [#31742](https://github.com/apache/camel/pull/31742) | [CAMEL-28283](https://issues.apache.org/jira/browse/CAMEL-28283) | Upgraded camel-pulsar to the Pulsar 5.0.1 client | 4.25.0 |
| [#31745](https://github.com/apache/camel/pull/31745) | [CAMEL-28284](https://issues.apache.org/jira/browse/CAMEL-28284) | A MongoDB `KeyValueRepository` with entry expiry, for the State Store, Idempotent Consumer, Aggregator and Cache EIP | 4.25.0 |
| [#32217](https://github.com/apache/camel/pull/32217) | [CAMEL-28003](https://issues.apache.org/jira/browse/CAMEL-28003) | SQL, Redis, Ehcache and Hazelcast repositories configurable from the catalog; `tableName` keeps statements that are set | 4.25.0 |
| [#32304](https://github.com/apache/camel/pull/32304) | [CAMEL-28779](https://issues.apache.org/jira/browse/CAMEL-28779) | A paused Kafka consumer resumes at the first record it did not process, so none are repeated or skipped | 4.25.0 |
| [#32305](https://github.com/apache/camel/pull/32305) | [CAMEL-28774](https://issues.apache.org/jira/browse/CAMEL-28774) | A negative SQL `fetchSize` reaches the driver, so MySQL can stream rows one at a time | 4.25.0 |

</details>

<details>
<summary><b>Show all 6 Apache Pulsar pull requests</b></summary>
<br>

| PR | What changed |
|---|---|
| [pulsar#28379](https://github.com/apache/pulsar/pull/28379) | Admin client closes the destination file when a function or package download fails before its request is sent |
| [#145](https://github.com/apache/pulsar-connectors/pull/145) | Regression tests proving the Redis sink keeps its socket options in cluster mode |
| [#156](https://github.com/apache/pulsar-connectors/pull/156) | `RedisSinkTest` on Testcontainers, reading the written value back, with a password-protected case |
| [#159](https://github.com/apache/pulsar-connectors/pull/159) | Upgraded the Debezium connectors from 3.4.3 to 3.7.1, fixing a Jersey 3 classpath clash |
| [#160](https://github.com/apache/pulsar-connectors/pull/160) | JDBC sink: a partly failed batch under auto-commit acks only what the driver committed |
| [#161](https://github.com/apache/pulsar-connectors/pull/161) | Git ignores the SQLite files the JDBC tests leave behind |

</details>

## Featured projects

### RepoMind: codebase intelligence for Java repositories

<a href="https://ayush0612005.github.io/repomind/"><img src="https://raw.githubusercontent.com/Ayush0612005/repomind/main/docs/images/demo.gif" alt="RepoMind: asking a question with cited answers, searching code, exploring a class, and the Grafana dashboard" width="100%"></a>

<p>
  <a href="https://ayush0612005.github.io/repomind/"><img src="assets/btn-demo.svg" alt="Try the RepoMind demo" height="34"></a>
  <a href="https://github.com/Ayush0612005/repomind"><img src="assets/btn-source.svg" alt="RepoMind source code" height="34"></a>
</p>

Ask questions about any GitHub Java repository and get answers that cite the exact lines. It also reviews pull
requests and serves AI coding agents as an **MCP server**.

- **Hybrid retrieval:** pgvector similarity and Postgres full-text search, fused with reciprocal rank fusion
- **Measured:** the right code is in the top 5 for **90%** of 40 labelled questions (keyword-only: 75%)
- **Cost and resilience:** two-tier answer cache, token budgets, and Claude → Ollama failover behind circuit breakers

`Java 25` `Spring Boot 4` `Spring AI` `PostgreSQL + pgvector` `Kafka` `Redis` `Resilience4j` `Testcontainers`

<details>
<summary><b>More details</b></summary>
<br>

- **Indexing:** Kafka ingestion with idempotent workers; JavaParser splits code into class outlines and per-method chunks
- **Caching and limits:** exact answers in Redis, similar questions in pgvector, per-client rate limits in Redis
- **Operated:** Prometheus metrics, a 30-panel Grafana dashboard, a production Compose stack behind Caddy

</details>

### RaftKV: a replicated key-value store on Raft, from scratch

<a href="https://github.com/Ayush0612005/raftkv#results"><img src="https://raw.githubusercontent.com/Ayush0612005/raftkv/main/docs/bench/throughput.svg" alt="RaftKV write throughput vs concurrent clients for 3-node and 5-node clusters" width="100%"></a>

<p>
  <a href="https://github.com/Ayush0612005/raftkv"><img src="assets/btn-source.svg" alt="RaftKV source code" height="34"></a>
  <a href="https://github.com/Ayush0612005/raftkv/tree/main/docs"><img src="assets/btn-reports.svg" alt="RaftKV design reports" height="34"></a>
  <a href="https://github.com/Ayush0612005/raftkv#results"><img src="assets/btn-bench.svg" alt="RaftKV benchmarks" height="34"></a>
</p>

A fault-tolerant key-value store on the Raft consensus algorithm in plain Java, no framework: the same problem
etcd and Kafka's KRaft solve internally.

- **Consensus and storage:** leader election, log replication, snapshots, and a write-ahead log with crash recovery
- **Tested against failure:** a linearizability checker, a simulated faulty network, and CI that kills and partitions a live cluster
- **Measured:** up to **16K writes/s** on 3 nodes with fsync, all on one laptop

`Java 25` `gRPC` `Protocol Buffers` `Virtual threads` `Docker Compose` `JUnit 5` `JMH` `GitHub Actions`

<details>
<summary><b>More details</b></summary>
<br>

- **Raft:** accelerated log backtracking, the §5.4.2 commit rule and InstallSnapshot
- **Write-ahead log:** CRC32C records, group-commit fsync and torn-write recovery; atomic snapshot files
- **Linearizable, exactly-once:** every operation goes through the log; a per-client dedup table (kept in snapshots) makes retries safe
- **Scaling:** group commit raises throughput ~40× from 1 to 128 clients
- **Documented:** every phase has a written design report and a test gate

</details>

### ClubHub: multi-tenant SaaS for college clubs

<a href="https://clubhub-mocha.vercel.app"><img src="https://raw.githubusercontent.com/Ayush0612005/clubhub-api/main/docs/screenshots/pipeline.png" alt="ClubHub recruitment pipeline" width="100%"></a>

<p>
  <a href="https://clubhub-mocha.vercel.app"><img src="assets/btn-live.svg" alt="Open the ClubHub live demo" height="34"></a>
  <a href="https://github.com/Ayush0612005/clubhub-api"><img src="assets/btn-source.svg" alt="ClubHub source code" height="34"></a>
</p>

Recruitment, events with signed QR tickets, verifiable PDF certificates and live notifications for college clubs.
The live demo needs no sign-up.

- **Tenant isolation in the database:** a PostgreSQL schema per club, with membership re-checked on every request
- **Event-driven:** Kafka events published after commit, idempotent consumers, a dead-letter topic, WebSocket push
- **Tested for real:** 204 tests on PostgreSQL 18, Kafka and Redis via Testcontainers, on every push

`Java 25` `Spring Boot 4` `PostgreSQL` `Kafka` `Redis` `WebSocket` `React 19` `TypeScript`

<details>
<summary><b>More details</b></summary>
<br>

- **Auth:** 15-minute JWTs and rotating refresh tokens; replaying an old one revokes the whole login
- **Correct under concurrency:** row locks keep event capacity exact; a unique constraint stops double check-ins
- **Campus directory:** a public list of the 75 clubs at SRM KTR

</details>

<details>
<summary><b>Show earlier projects</b></summary>
<br>

| Project | What it is | Stack |
|---|---|---|
| [E-Commerce Full Stack](https://github.com/Ayush0612005/ecommerce-fullstack) · [live](https://ecommerce-frontend-3oyq.onrender.com) | Store with JWT auth, cart, coupons, checkout, orders and an admin dashboard | Spring Boot, React, TypeScript, TiDB Cloud, Docker |
| [Expense Tracker](https://github.com/Ayush0612005/expense_tracker) | REST API for expenses, budgets, recurring entries and reports, with Redis caching | Spring Boot, MySQL, Redis, JWT |
| [URL Shortener](https://github.com/Ayush0612005/url-shortener-springboot) | Short links with expiry dates, Redis caching and click analytics | Spring Boot, MySQL, Redis, JWT, JUnit |
| [Library Management System](https://github.com/Ayush0612005/library-management-system-springboot) | Books, students and issue/return workflows behind Spring Security | Spring Boot, Spring Data JPA, MySQL, JWT |

</details>

## Tech stack

| Area | Tools |
|---|---|
| **Languages** | Java · Python · C · C++ · TypeScript · SQL |
| **Backend** | Spring Boot · Spring Security · Spring AI · Apache Camel · JPA / Hibernate · REST · gRPC · JWT · WebSocket · Flyway · Resilience4j |
| **Distributed systems** | Raft consensus · Write-ahead logging · Snapshots · Protocol Buffers · Fault injection · Linearizability testing |
| **AI and retrieval** | RAG · pgvector · Hybrid search · Embeddings · Ollama · Claude API · MCP |
| **Data and messaging** | PostgreSQL · MySQL · MongoDB · Redis · Apache Kafka · Apache Pulsar |
| **Testing and operations** | JUnit 5 · Mockito · Testcontainers · JMH · Docker · GitHub Actions · Prometheus · Grafana · AWS S3 / SES · Render · Vercel |

## Recognition

- **1st prize, NitroStack Hackathon**
- Smart India Hackathon 2026 (Smart Automation) · Samsung PRISM GenAI Hackathon 2026 (Agentic Code Intelligence track)

**Currently exploring:** system design · consensus and storage engines · evaluating RAG systems · AWS

## Contact

Open to remote internships and jobs. The best way to reach me is [LinkedIn](https://www.linkedin.com/in/ayush-kulshreshtha-dev) or [email](mailto:ayushkulshreshtha37@gmail.com).
