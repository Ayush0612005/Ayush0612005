<h1 align="center">Ayush Kulshreshtha</h1>

<p align="center">
  <b>Java backend and distributed systems. Contributor to Apache Camel, Apache Pulsar and Spring AI.</b>
</p>

<p align="center">
  B.Tech CSE student at SRM Institute of Science and Technology (2025–2029), CGPA 9.1 / 10.<br>
  Open to remote internships and jobs.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/ayush-kulshreshtha-dev"><img src="assets/btn-linkedin.svg" alt="LinkedIn" height="32"></a>
  <a href="mailto:ayushkulshreshtha37@gmail.com"><img src="assets/btn-email.svg" alt="Email" height="32"></a>
</p>

<p align="center">
  <a href="#open-source">Open source</a> · <a href="#featured-projects">Projects</a> · <a href="#tech-stack">Tech stack</a> · <a href="#recognition">Recognition</a> · <a href="#contact">Contact</a>
</p>

I build backend systems in Java and Spring Boot, and I care about what makes them hold up in production:
tests against real infrastructure, measured results, cost control and observability.

- **Upstream:** bug fixes, performance work and features in Apache Camel, Apache Pulsar, OpenTelemetry, Spring AI and Keycloak
- **Own work:** a Raft-based replicated key-value store written from scratch, a RAG service for Java codebases, and a multi-tenant SaaS on Kafka

## Open source

**[52 merged pull requests](https://github.com/search?q=author%3AAyush0612005+is%3Apr+is%3Amerged+-user%3AAyush0612005+-repo%3AYushBytes%2FStartup+-repo%3Amicrosoft%2Fwinget-pkgs&type=pullrequests)** in 12 repositories, 46 of them at the Apache Software Foundation.

| Project | Merged | Bug&nbsp;fixes | Features | Performance | Improvements | Maintenance | Reviews |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Apache&nbsp;Camel | [36](https://github.com/search?q=author%3AAyush0612005+is%3Apr+is%3Amerged+repo%3Aapache%2Fcamel&type=pullrequests) | 19 | 6 | 3 | 6 | 2 | 7 |
| Camel Spring&nbsp;Boot, website | [2](https://github.com/search?q=author%3AAyush0612005+is%3Apr+is%3Amerged+repo%3Aapache%2Fcamel-spring-boot+repo%3Aapache%2Fcamel-website&type=pullrequests) | 1 | – | – | – | 1 | – |
| Apache&nbsp;Pulsar | [6](https://github.com/search?q=author%3AAyush0612005+is%3Apr+is%3Amerged+repo%3Aapache%2Fpulsar+repo%3Aapache%2Fpulsar-connectors&type=pullrequests) | 1 | – | – | 1 | 4 | 3 |
| Other&nbsp;projects | 8 | 4 | 2 | 2 | – | – | 2 |
| **Total** | **52** | **25** | **8** | **5** | **7** | **7** | [**12**](https://github.com/search?q=reviewed-by%3AAyush0612005+-author%3AAyush0612005+-user%3AAyush0612005+-repo%3AYushBytes%2FStartup+is%3Apr&type=pullrequests) |

### Top contributions

| Project | Contribution | Type | PR |
|---|---|---|---|
| Apache Camel | MongoDB-backed key-value repository | Feature | [#31745](https://github.com/apache/camel/pull/31745) |
| Apache Camel | TLS host name verification for clients | Feature | [#31066](https://github.com/apache/camel/pull/31066) [#31220](https://github.com/apache/camel/pull/31220) [#31221](https://github.com/apache/camel/pull/31221) |
| Apache Camel | Removed a quadratic slowdown in route management | Performance | [#30255](https://github.com/apache/camel/pull/30255) [#30276](https://github.com/apache/camel/pull/30276) |
| Apache Camel | Kafka consumer resumes at the right record | Bug fix | [#32304](https://github.com/apache/camel/pull/32304) |
| Apache Pulsar | JDBC sink acks only what was committed | Improvement | [#160](https://github.com/apache/pulsar-connectors/pull/160) |
| Spring AI | Bulk upserts for MongoDB Atlas, **15–22× faster** | Performance | [#7350](https://github.com/spring-projects/spring-ai/pull/7350) |
| OpenTelemetry | `getSpanContext()` on bridged spans, **~135 ns → 1 ns** | Performance | [#20442](https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/20442) |
| Apache SkyWalking | HttpClient 5 plugin keeps the caller's span active | Bug fix | [#832](https://github.com/apache/skywalking-java/pull/832) |
| Keycloak | Fixed HTTP 500 on time-based policies | Bug fix | [#53517](https://github.com/keycloak/keycloak/pull/53517) |

**Merged in:** [Apache Camel](https://github.com/apache/camel) · [Apache Pulsar](https://github.com/apache/pulsar) · [Apache SkyWalking](https://github.com/apache/skywalking-java) · [Apache ShardingSphere](https://github.com/apache/shardingsphere) · [Spring AI](https://github.com/spring-projects/spring-ai) · [OpenTelemetry](https://github.com/open-telemetry/opentelemetry-java-instrumentation) · [Keycloak](https://github.com/keycloak/keycloak) · [Spring Lens](https://github.com/sdlc-pro/spring-lens) · [Yosys](https://github.com/YosysHQ/yosys)

**Design proposal:** [PIP-503](https://github.com/apache/pulsar/pull/27647), topic-scoped subscription permissions for Apache Pulsar, now in the community vote

## Featured projects

### RepoMind: codebase intelligence for Java repositories

<a href="https://ayush0612005.github.io/repomind/"><img src="https://raw.githubusercontent.com/Ayush0612005/repomind/main/docs/images/demo.gif" alt="RepoMind: asking a question with cited answers, searching code, exploring a class, and the Grafana dashboard" width="100%"></a>

<p>
  <a href="https://ayush0612005.github.io/repomind/"><img src="assets/btn-demo.svg" alt="Try the RepoMind demo" height="32"></a>
  <a href="https://github.com/Ayush0612005/repomind"><img src="assets/btn-source.svg" alt="RepoMind source code" height="32"></a>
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
  <a href="https://github.com/Ayush0612005/raftkv"><img src="assets/btn-source.svg" alt="RaftKV source code" height="32"></a>
  <a href="https://github.com/Ayush0612005/raftkv/tree/main/docs"><img src="assets/btn-reports.svg" alt="RaftKV design reports" height="32"></a>
  <a href="https://github.com/Ayush0612005/raftkv#results"><img src="assets/btn-bench.svg" alt="RaftKV benchmarks" height="32"></a>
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
  <a href="https://clubhub-mocha.vercel.app"><img src="assets/btn-live.svg" alt="Open the ClubHub live demo" height="32"></a>
  <a href="https://github.com/Ayush0612005/clubhub-api"><img src="assets/btn-source.svg" alt="ClubHub source code" height="32"></a>
</p>

Recruitment, events with signed QR tickets, verifiable PDF certificates and live notifications for college clubs.
The live demo needs no sign-up.

- **Tenant isolation in the database:** a PostgreSQL schema per club, with membership re-checked on every request
- **Event-driven:** Kafka events published after commit, idempotent consumers, a dead-letter topic, WebSocket push
- **Tested for real:** 205 tests on every push, 173 of them on PostgreSQL 18, Kafka and Redis via Testcontainers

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
