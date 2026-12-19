# Priyansh Sultania

**Gen AI and full stack engineer.** I work on AI products as whole systems: the interface, the APIs, the event pipeline, the retrieval layer, and the monitoring that shows whether it all works.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/system-dark.svg">
  <img src="assets/system-light.svg" width="100%" alt="Reference architecture: a Next.js app calls API services backed by Redis. The APIs publish events to Kafka, AI workers consume them, search PostgreSQL with pgvector and call language models. Prometheus collects metrics and Grafana displays them.">
</picture>

<p align="center"><sub>A reference architecture for an event-driven AI product, using the tools I work with.</sub></p>

## Distributed systems

| Concern | Tools | What I think about |
| :-- | :-- | :-- |
| **Event streaming** | Kafka | Partition keys and ordering, consumer groups and lag, idempotent consumers, retries and dead-letter topics |
| **Caching and coordination** | Redis | Cache-aside, expiry and invalidation, rate limiting, stampede protection |
| **Metrics and alerting** | Prometheus | Request rate, errors and latency, histograms, label cardinality, alerts on symptoms |
| **Dashboards** | Grafana | Service health, consumer lag, latency percentiles, tracking against SLOs |
| **Failure handling** | Patterns | Timeouts, backoff with jitter, circuit breakers, backpressure |

## Selected work

**Aidly** (private)<br>
An AI assistant backend that chats over documents, CSV files, databases and the web. Supports OpenAI and Amazon Bedrock models, with embeddings stored in PostgreSQL.<br>
<sub>TypeScript, Express, LangChain, Prisma, pgvector, Docker</sub>

**[FastAPI Blog](https://github.com/psultania1000/fastapi)**<br>
A REST API and server-rendered site for users and posts, with validation and tests.<br>
<sub>Python, FastAPI, SQLAlchemy, Pydantic</sub>

**[ML Playground](https://github.com/psultania1000/ml-playground)**<br>
Notebooks on feature engineering, exploratory analysis, regression and classification.<br>
<sub>Python, scikit-learn, pandas</sub>

**[Next Foodies](https://github.com/psultania1000/next-foodies)**<br>
A recipe sharing app built on the Next.js App Router.<br>
<sub>Next.js, React, SQLite</sub>

## Stack

| Area | Tools |
| :-- | :-- |
| **Gen AI** | LangChain, OpenAI API, Amazon Bedrock, RAG, pgvector |
| **Backend** | Python, FastAPI, Node.js, Express, PostgreSQL, Prisma |
| **Infrastructure** | Kafka, Redis, Prometheus, Grafana, Docker |
| **Frontend** | TypeScript, React, Next.js, Tailwind CSS |
| **Machine learning** | scikit-learn, pandas, MLflow |
