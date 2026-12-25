## Hi, I'm Irvan

Backend engineer working in **Go**, with 9 years of experience. At Tokopedia I built backend services for a marketplace serving 100M+ users, mostly on the asynchronous side: queue consumers, rate limiting and traffic priority, service boundaries, and the cost of running them. I design the architecture and write the code that ships, these days with AI as a working partner rather than an autopilot. I set the design and the tests, and I own what ships.

### Selected work (Tokopedia, 2018 – 2026)

- **Consumer resiliency.** Designed the multi-channel routing architecture around a distributed leaky-bucket rate limiter for a product-listing ingestion service fed by 30+ publishers over a 2.8B-document corpus. Monthly CPU-spike incidents: Elasticsearch −98%, Redis −92%, app −90%. The shared library was adopted by 3 further teams.
- **Service decomposition.** Extracted in-app campaign management from a shared monolith, with datastore isolation and a rollout switcher with instant rollback. Rolled out in 5 stages over two days with zero production incidents; latency 1,580 ms → 784 ms, error rate −75%.
- **Migration at scale.** Led an 8-service search-domain migration to a new cloud platform with zero production incidents. Separately, decommissioned 3 grocery services with 66 service connections and 22 NSQ channels across 16 teams, and retired a legacy Elasticsearch cluster.

### On GitHub

- [context-debug](https://github.com/iruvan/context-debug): a tiny Go package that collects per-dependency-call debug data on a `context.Context`.
- [tdd-training](https://github.com/iruvan/tdd-training): Go TDD examples with table-driven tests, benchmarks, and mocking for DB (pgxmock), HTTP (httptest) and gRPC (gomock).

### Publications

Two defensive publications in The IP.com Journal and one peer-reviewed journal paper:

- Message queue consumer resiliency with a distributed leaky-bucket rate limiter and multi-channel routing (2023): [IPCOM/000272821](https://priorart.ip.com/IPCOM/000272821)
- Product data archival for storage optimization in e-commerce (2024): [IPCOM/000273570](https://priorart.ip.com/IPCOM/000273570)
- Blockchain-based product qualification system for e-marketplaces using Practical Byzantine Fault Tolerance, JIPI Vol. 8 No. 4 (2023): [article](https://jurnal.stkippgritulungagung.ac.id/index.php/jipi/article/view/4001/1720)

### Stack

Go · NSQ · Kafka · Elasticsearch · PostgreSQL · Redis · gRPC · GraphQL · GCP · AWS · Docker · Grafana · New Relic

### Contact

[LinkedIn](https://www.linkedin.com/in/irvanniz007)
