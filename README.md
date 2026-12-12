# Ayush Kulshreshtha

**Java backend developer · B.Tech Computer Science at SRMIST**

I build backend systems with Java and Spring Boot: multi-tenant SaaS, event-driven pipelines with
Kafka, retrieval-augmented services around LLMs, and distributed systems from first principles (a
Raft-based replicated key-value store). I care about the parts that make them hold up:
tests against real infrastructure, measured quality, cost control and observability. I also
contribute fixes to open-source Java projects such as Apache Camel, Apache Pulsar, Apache ShardingSphere, OpenTelemetry, Apache SkyWalking, Spring AI and Keycloak.

`CGPA 9.2 / 10` · `1st Place, NitroStack Hackathon` · `26 upstream PRs merged` · `190+ LeetCode`

---

## Featured projects

### [RepoMind](https://github.com/Ayush0612005/repomind): codebase intelligence for Java repositories

**[Try the demo](https://ayush0612005.github.io/repomind/)** · [Source](https://github.com/Ayush0612005/repomind)

<a href="https://ayush0612005.github.io/repomind/"><img src="https://raw.githubusercontent.com/Ayush0612005/repomind/main/docs/images/demo.gif" alt="RepoMind: asking a question with cited answers, searching code, exploring a class, and the Grafana dashboard" width="720"></a>

Ask a GitHub Java repository questions and get answers that cite the exact lines. RepoMind also
reviews pull requests from GitHub webhooks and serves AI coding agents as an **MCP server**.

- **Indexing:** Kafka ingestion with idempotent workers; JavaParser splits code into class outlines and per-method chunks
- **Hybrid retrieval:** pgvector similarity + Postgres full-text search, fused with reciprocal rank fusion
- **Cost and resilience:** two-tier answer cache (Redis + pgvector semantic), per-client rate limits and token budgets in Redis, Claude → Ollama failover behind circuit breakers
- **Measured:** a 40-question labelled eval gates CI; hybrid search finds the right code in the top 5 for **90%** of questions (keyword-only: 75%)
- **Operated:** Prometheus metrics, a 30-panel Grafana dashboard, a production Compose stack behind Caddy

`Java 25` `Spring Boot 4` `Spring AI` `PostgreSQL + pgvector` `Kafka` `Redis` `Resilience4j` `Testcontainers`

### [RaftKV](https://github.com/Ayush0612005/raftkv): a replicated key-value store on Raft, from scratch

**[Source, design reports and benchmarks](https://github.com/Ayush0612005/raftkv)**

<a href="https://github.com/Ayush0612005/raftkv#results"><img src="https://raw.githubusercontent.com/Ayush0612005/raftkv/main/docs/bench/throughput.svg" alt="RaftKV write throughput vs concurrent clients for 3-node and 5-node clusters" width="720"></a>

A fault-tolerant key-value store built on the Raft consensus algorithm in plain Java (no framework): the same
problems etcd and Kafka's KRaft solve internally. Every phase has a written design report and a test gate.

- **Consensus:** leader election, log replication with accelerated backtracking, the commit rule from §5.4.2, snapshots and InstallSnapshot
- **Own storage engine:** append-only write-ahead log with CRC32C records, group-commit fsync and torn-write recovery; atomic snapshot files
- **Exactly-once and linearizable:** every operation goes through the log; a per-client dedup table (kept in snapshots) makes retries safe
- **Tested against failure:** a simulated network that drops, delays, reorders and partitions messages and crashes nodes; a linearizability checker; CI kills and partitions a live Docker cluster
- **Measured:** up to **16K writes/s** on 3 nodes with fsync; group commit scales throughput ~40x from 1 to 128 clients

`Java 25` `gRPC` `Protocol Buffers` `Virtual threads` `Docker Compose` `JUnit 5` `JMH` `GitHub Actions`

### [ClubHub](https://github.com/Ayush0612005/clubhub-api): multi-tenant SaaS for college clubs

**[Try the live demo](https://clubhub-mocha.vercel.app)** (one click, no sign-up) · [Source](https://github.com/Ayush0612005/clubhub-api)

<a href="https://clubhub-mocha.vercel.app"><img src="https://raw.githubusercontent.com/Ayush0612005/clubhub-api/main/docs/screenshots/pipeline.png" alt="ClubHub recruitment pipeline" width="720"></a>

Recruitment pipelines, events with signed QR tickets, verifiable PDF certificates and live
notifications for college clubs, plus a public directory of the 75 clubs at SRM KTR.

- **Tenant isolation in the database:** a PostgreSQL schema per club, selected from a signed JWT claim, with membership re-checked on every request
- **Auth:** 15-minute JWTs and rotating refresh tokens; replaying an old one revokes the whole login
- **Correct under concurrency:** row locks keep event capacity exact; a unique constraint stops double check-ins
- **Event-driven:** domain events published to Kafka after commit, idempotent consumers, a dead-letter topic, WebSocket push
- **Tested for real:** 204 tests on PostgreSQL 18, Kafka and Redis via Testcontainers, on every push

`Java 25` `Spring Boot 4` `PostgreSQL` `Kafka` `Redis` `WebSocket` `React 19` `TypeScript`

### Earlier projects

| Project | What it is | Stack |
|---|---|---|
| [E-Commerce Full Stack](https://github.com/Ayush0612005/ecommerce-fullstack) · [live](https://ecommerce-frontend-3oyq.onrender.com) | Store with JWT auth, cart, checkout, payments, orders and an admin dashboard | Spring Boot, React, TypeScript, TiDB Cloud, Docker |
| [Expense Tracker](https://github.com/Ayush0612005/expense_tracker) | REST API with Redis caching and Kafka event-driven auditing | Spring Boot, MySQL, Redis, Kafka, JWT |
| [URL Shortener](https://github.com/Ayush0612005/url-shortener-springboot) | Short links with Redis cache-aside redirects and click analytics | Spring Boot, MySQL, Redis, JWT, JUnit |
| [Library Management System](https://github.com/Ayush0612005/library-management-system-springboot) | Books, users and issue/return workflows behind Spring Security | Spring Boot, Spring Data JPA, MySQL, JWT |

---

## Open source

| Project | Contribution | Status |
|---|---|---|
| [Apache Camel](https://github.com/apache/camel) | [#30255](https://github.com/apache/camel/pull/30255): fixed [CAMEL-26893](https://issues.apache.org/jira/browse/CAMEL-26893), where adding routes with explicit ids slowed down quadratically: removing a route walked the endpoints of every route even when nothing was removed. [#30276](https://github.com/apache/camel/pull/30276): fixed the follow-up suggested in review, [CAMEL-27094](https://issues.apache.org/jira/browse/CAMEL-27094), making `removeAllRoutes()` linear by gathering the endpoints in use once and reference-counting them, while staying correct when routes are added during the removal. [#30509](https://github.com/apache/camel/pull/30509): fixed [CAMEL-27235](https://issues.apache.org/jira/browse/CAMEL-27235), where an HTTP form field without `=` (such as `curl -d "some text"`) failed with a 500: the camel-http and camel-netty-http consumers now parse form bodies like the WHATWG URL-encoded parser, and consumers and producers skip header names that are not valid RFC 9110 tokens. [#30514](https://github.com/apache/camel/pull/30514): fixed [CAMEL-27194](https://issues.apache.org/jira/browse/CAMEL-27194), where camel-mongodb update, findOneAndUpdate and aggregate did not read a `byte[]` JSON body (as sent by Kafka or a file): an aggregate pipeline of 2 stages became 39, while keeping the parse error of a malformed body as the cause. [#30916](https://github.com/apache/camel/pull/30916): fixed [CAMEL-27310](https://issues.apache.org/jira/browse/CAMEL-27310), the follow-up from review: camel-undertow wrote a header whose name is not a valid HTTP token as it is, and the camel-vertx-http producer failed the exchange on one; both now skip such names. [#30917](https://github.com/apache/camel/pull/30917): fixed [CAMEL-27327](https://issues.apache.org/jira/browse/CAMEL-27327), the MongoDB follow-up: list bodies that arrive as a stream, a stream cache or a file (from Kafka, HTTP or a file consumer) are read as JSON text once, and a body that is not a JSON array fails with a clear error instead of a NullPointerException. [#31040](https://github.com/apache/camel/pull/31040): fixed [CAMEL-27702](https://issues.apache.org/jira/browse/CAMEL-27702) in camel-ssh: `channelOpenTimeout` and `idleTimeout` now take effect, a refused or timed-out channel, a missing key and a misconfigured endpoint fail with clear errors instead of NullPointerExceptions, without printing inline private keys. [#31066](https://github.com/apache/camel/pull/31066): fixed [CAMEL-25650](https://issues.apache.org/jira/browse/CAMEL-25650) by adding `endpointIdentificationAlgorithm` to `SSLContextClientParameters`, so a client can turn on host name verification (such as `HTTPS`) for its TLS sockets, with a real-handshake test that passes for `localhost` and fails for an IP address the certificate does not name. [#31220](https://github.com/apache/camel/pull/31220) and [#31221](https://github.com/apache/camel/pull/31221): the follow-ups from that review, [CAMEL-28012](https://issues.apache.org/jira/browse/CAMEL-28012) and [CAMEL-28013](https://issues.apache.org/jira/browse/CAMEL-28013), make the option configurable with `camel.ssl.endpointIdentificationAlgorithm` and in Spring XML, and apply it to the netty and netty-http clients, whose `SSLEngine` does not get it from the socket factory. [#31340](https://github.com/apache/camel/pull/31340): fixed five camel-mongodb problems ([CAMEL-27937](https://issues.apache.org/jira/browse/CAMEL-27937)), such as tailable consumers that silently re-read the whole collection and the producer overriding the write concern of the client. [#31341](https://github.com/apache/camel/pull/31341): fixed four camel-pulsar problems ([CAMEL-27940](https://issues.apache.org/jira/browse/CAMEL-27940)), such as a leaked `PulsarClient` and the wrong batch size being passed. [#31697](https://github.com/apache/camel/pull/31697): camel-mongodb creates the indexes of a dynamic collection once instead of on every message ([CAMEL-28273](https://issues.apache.org/jira/browse/CAMEL-28273)). [#31742](https://github.com/apache/camel/pull/31742): upgraded camel-pulsar to the Pulsar 5.0.1 client ([CAMEL-28283](https://issues.apache.org/jira/browse/CAMEL-28283)). [#31745](https://github.com/apache/camel/pull/31745): added a MongoDB `KeyValueRepository` with entry expiry, usable by the State Store component, the Idempotent Consumer, the Aggregator and the Cache EIP ([CAMEL-28284](https://issues.apache.org/jira/browse/CAMEL-28284)). The first seven ship in Camel 4.24.0, the last eight in 4.25.0. | ✅ Merged |
| [OpenTelemetry Java Instrumentation](https://github.com/open-telemetry/opentelemetry-java-instrumentation) | [#20442](https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/20442): removes a redundant span-context conversion in the API bridge ([#20340](https://github.com/open-telemetry/opentelemetry-java-instrumentation/issues/20340)) by unwrapping bridged spans and lazily caching the immutable `SpanContext`. In an independent JMH benchmark, `getSpanContext()` on a bridged span went from ~135 ns to 1 ns and `Context.with(span)` became ~3x faster. | ✅ Merged |
| [Apache SkyWalking Java agent](https://github.com/apache/skywalking-java) | [#832](https://github.com/apache/skywalking-java/pull/832): fixed [apache/skywalking#14097](https://github.com/apache/skywalking/issues/14097), where the HttpClient 5.x plugin could stop the caller's active span. Reworked the async exit-span lifecycle, enabled tracing for HttpClient 5.4+ and extended tests to 5.0–5.6. Ships in agent 9.8.0. | ✅ Merged |
| [Spring AI](https://github.com/spring-projects/spring-ai) | [#7350](https://github.com/spring-projects/spring-ai/pull/7350): added opt-in bulk upserts to `MongoDBAtlasVectorStore` ([#7285](https://github.com/spring-projects/spring-ai/issues/7285)). Writes go as ordered bulk replacements in bounded batches, keeping per-document save semantics on failure; 15–22x faster for 2,000 documents on Atlas local. | ✅ Merged |
| [Keycloak](https://github.com/keycloak/keycloak) | [#53517](https://github.com/keycloak/keycloak/pull/53517): fixed [#53456](https://github.com/keycloak/keycloak/issues/53456), where time-based policies saved from the Admin Console made every permission using them fail with HTTP 500. Blank repeat fields now count as unset, with regression tests. | ✅ Merged |
| [Apache Pulsar Connectors](https://github.com/apache/pulsar-connectors) | [#145](https://github.com/apache/pulsar-connectors/pull/145): regression tests proving the Redis sink keeps its socket options in cluster mode, plus a small refactor that makes the client options testable ([#131](https://github.com/apache/pulsar-connectors/issues/131)). [#156](https://github.com/apache/pulsar-connectors/pull/156): moved `RedisSinkTest` from an embedded Redis binary to a Testcontainers image, made it read the written value back, and added a password-protected case ([#112](https://github.com/apache/pulsar-connectors/issues/112)). [#161](https://github.com/apache/pulsar-connectors/pull/161): made git ignore the SQLite database files the JDBC tests leave behind. [#160](https://github.com/apache/pulsar-connectors/pull/160): JDBC sink flush error handling: a partly failed batch under auto-commit acks only the items the driver is known to have committed. [#159](https://github.com/apache/pulsar-connectors/pull/159): upgraded the Debezium connectors from 3.4.3 to 3.7.1.Final, fixing a Jersey 3 classpath clash and keeping Debezium's dependency versions out of the other connectors. | ✅ Merged |
| [Apache ShardingSphere](https://github.com/apache/shardingsphere) | [#40494](https://github.com/apache/shardingsphere/pull/40494): fixed [#40290](https://github.com/apache/shardingsphere/issues/40290), where the Firebird proxy rejected strings in alternative quotes such as `Q'{...}'`: the Firebird parser now reads them and normalizes them to ordinary string literals, keeping single and consecutive apostrophes intact through INSERT rewriting. | ✅ Merged |
| [Spring Lens](https://github.com/sdlc-pro/spring-lens) | [#312](https://github.com/sdlc-pro/spring-lens/pull/312): added `BeanProxyInfoInspector`, surfacing Spring bean proxy details in the Bean Explorer. | ✅ Merged |

---

## What I work with

**Languages**  
`Java` `Python` `C` `C++` `TypeScript` `SQL`

**Backend**  
`Spring Boot` `Spring Security` `Spring AI` `JPA / Hibernate` `REST APIs` `JWT` `WebSocket (STOMP)` `Flyway` `Resilience4j`

**AI and retrieval**  
`RAG` `pgvector` `Hybrid search` `Embeddings` `Ollama` `Claude API` `MCP`

**Distributed systems**  
`Raft consensus` `Write-ahead logging` `Snapshots` `gRPC` `Protocol Buffers` `Fault injection` `Linearizability testing`

**Data and messaging**  
`PostgreSQL` `MySQL` `MongoDB` `Redis` `Apache Kafka`

**Testing, DevOps and cloud**  
`JUnit 5` `Mockito` `Testcontainers` `JMH` `Docker` `GitHub Actions` `Prometheus` `Grafana` `AWS S3 / SES` `Render` `Vercel`

---

## GitHub Activity

<img src="assets/github-activity-radar.svg" alt="Radar chart of GitHub contributions over the last 12 months: commits, pull requests, issues and code reviews" width="480">

Counts come from the GitHub GraphQL API and are refreshed daily by [a workflow](https://github.com/Ayush0612005/Ayush0612005/blob/main/.github/workflows/update-activity.yml).

---

## Achievements

- **1st Place, NitroStack Hackathon**
- Smart India Hackathon 2026 (Smart Automation theme); Samsung PRISM GenAI Hackathon 2026, Agentic Code Intelligence track
- **170+ LeetCode problems** in Java: arrays, strings, linked lists, binary search, sorting, recursion
- Member, AWS Student Builder Group (Cloud & DevOps) at SRM KTR

## Education

**SRM Institute of Science and Technology, Kattankulathur**  
B.Tech, Computer Science and Engineering · 2025–2029 · CGPA 9.2 / 10

## Currently learning

System design · Distributed systems (consensus, storage engines) · Evaluating RAG systems · AWS · Advanced DSA

---

## Say hi

[LinkedIn](https://www.linkedin.com/in/ayush-kulshreshtha-dev) · [Email](mailto:ayushkulshreshtha37@gmail.com) · [GitHub](https://github.com/Ayush0612005)
