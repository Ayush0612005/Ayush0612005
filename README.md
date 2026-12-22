# Ayush Kulshreshtha

**Java backend engineer working on distributed systems. Contributor to Apache Camel and Apache Pulsar.**

[LinkedIn](https://www.linkedin.com/in/ayush-kulshreshtha-dev) · [Email](mailto:ayushkulshreshtha37@gmail.com) · [28 merged upstream PRs](https://github.com/search?q=author%3AAyush0612005+is%3Apr+is%3Amerged+-user%3AAyush0612005&type=pullrequests)

I build backend systems in Java and Spring Boot, and fix bugs and performance problems in the open-source projects they depend on. I'm in my second year of B.Tech CSE at SRM Institute of Science and Technology (2025–2029, CGPA 9.1).

**Open to backend and distributed-systems internships for 2027.**

## Projects

### [RaftKV](https://github.com/Ayush0612005/raftkv): replicated key-value store on Raft

Leader election, log replication, snapshots and a write-ahead log in plain Java 25, with no framework. Clients get linearizable, exactly-once operations.

- **16,000 writes/s** on a 3-node cluster with fsync on (128 clients, all nodes on one laptop). Group commit scales throughput about 40× from a single client.
- Tested with a fault-injecting network and a linearizability checker. CI kills and partitions a real Docker cluster on every push.

`Java 25` `gRPC` `Protocol Buffers` `JMH` `Docker` · [Benchmarks](https://github.com/Ayush0612005/raftkv#results) · [Design reports](https://github.com/Ayush0612005/raftkv/tree/main/docs)

### [RepoMind](https://github.com/Ayush0612005/repomind): code search and Q&A for Java repositories

Answers questions about a codebase with citations to the exact lines, reviews pull requests, and serves coding agents over MCP.

- Hybrid pgvector and full-text retrieval finds the right code in the **top 5 for 90%** of a 40-question eval, against 75% for keyword search alone. The eval gates CI.
- Kafka ingestion with idempotent workers, a two-tier answer cache, token budgets in Redis, and model failover behind circuit breakers.

`Spring Boot 4` `Spring AI` `PostgreSQL` `Kafka` `Redis` `Grafana` · [Demo](https://ayush0612005.github.io/repomind/)

### [ClubHub](https://github.com/Ayush0612005/clubhub-api): multi-tenant SaaS for college clubs

Recruitment pipelines, event tickets with signed QR codes, and verifiable certificates.

- Each club has its own PostgreSQL schema, so tenant isolation doesn't depend on every query being written correctly.
- **204 tests** against real PostgreSQL, Kafka and Redis on every push.

`Spring Boot 4` `PostgreSQL` `Kafka` `Redis` `React` `TypeScript` · [Live demo, no sign-up](https://clubhub-mocha.vercel.app)

## Open source

28 merged pull requests across 9 repositories, 24 of them in Apache Software Foundation projects.

| Project | Merged | Selected work |
|---|:---:|---|
| [Apache Camel](https://github.com/apache/camel/pulls?q=is%3Apr+author%3AAyush0612005+is%3Amerged) | 16 | [Removed a quadratic slowdown](https://github.com/apache/camel/pull/30255) when adding routes · [TLS host name verification](https://github.com/apache/camel/pull/31066) · [MongoDB key-value repository](https://github.com/apache/camel/pull/31745) |
| [Apache Pulsar Connectors](https://github.com/apache/pulsar-connectors/pulls?q=is%3Apr+author%3AAyush0612005+is%3Amerged) | 5 | [Debezium 3.7.1 upgrade](https://github.com/apache/pulsar-connectors/pull/159) · [JDBC sink batch-failure handling](https://github.com/apache/pulsar-connectors/pull/160) |
| [Apache Pulsar](https://github.com/apache/pulsar/pull/28379) | 1 | File leak when a function or package download fails |
| [Apache SkyWalking](https://github.com/apache/skywalking-java/pull/832) | 1 | HttpClient 5.x plugin no longer closes the caller's active span (agent 9.8.0) |
| [Apache ShardingSphere](https://github.com/apache/shardingsphere/pull/40494) | 1 | Alternative quoted strings in the Firebird SQL parser |
| [Spring AI](https://github.com/spring-projects/spring-ai/pull/7350) | 1 | Bulk upserts for the MongoDB Atlas vector store, 15–22× faster |
| [OpenTelemetry Java](https://github.com/open-telemetry/opentelemetry-java-instrumentation/pull/20442) | 1 | `getSpanContext()` on bridged spans, from about 135 ns to 1 ns |
| [Keycloak](https://github.com/keycloak/keycloak/pull/53517) | 1 | HTTP 500 on permissions that use a time-based policy |
| [Spring Lens](https://github.com/sdlc-pro/spring-lens/pull/312) | 1 | Bean proxy details in the Bean Explorer |

**Design proposal:** author of [PIP-503](https://github.com/apache/pulsar/pull/27647), topic-scoped subscription permissions for Apache Pulsar. The vote is open.

## Tools

**Backend:** Java, Spring Boot, Spring Security, JPA/Hibernate, gRPC, REST<br>
**Data and messaging:** PostgreSQL, MySQL, Redis, MongoDB, Kafka, Pulsar<br>
**Testing and operations:** JUnit 5, Testcontainers, JMH, Docker, GitHub Actions, Prometheus, Grafana

<sub>1st place, NitroStack Hackathon. Also building [Kargan](https://ayush0612005.github.io/kargan-releases/), a Windows app where one coding agent writes, another reviews, and nothing lands without approval.</sub>
