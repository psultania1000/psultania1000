# Priyansh Sultania

**Senior full stack engineer, working on agentic AI and distributed systems.** I take products from the interface to production: APIs, event pipelines, AI agents, deployment, and the monitoring that shows whether it all works.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/system-dark.svg">
  <img src="assets/system-light.svg" width="100%" alt="Reference architecture: a Next.js app calls API services backed by Redis. The APIs publish events to Kafka, AI workers consume them, search PostgreSQL with pgvector and call language models. Prometheus collects metrics and Grafana displays them.">
</picture>

<p align="center"><sub>A reference architecture for an event-driven AI product, using the tools I work with.</sub></p>

## Agentic AI

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/agent-dark.svg">
  <img src="assets/agent-light.svg" width="100%" alt="Agent loop: a goal goes to a planner, which acts through tools and evaluates the result, then either replans or answers. Memory, guardrails and human review support the loop.">
</picture>

| Concern | Tools | What I think about |
| :-- | :-- | :-- |
| **Orchestration** | LangGraph, LangChain | Explicit state, bounded loops, checkpoints and resuming, when a plain workflow beats an agent |
| **Tool use** | MCP, function calling | Narrow tools, validated inputs, least privilege, safe retries |
| **Retrieval and memory** | pgvector, Redis | Chunking, hybrid search, reranking, citations, short and long-term memory |
| **Evaluation** | Test sets, LLM judges | Task success, grounding, regression checks before a prompt or model change ships |
| **Safety and cost** | Guardrails, tracing | Prompt injection, human approval for risky actions, token budgets, model fallbacks |

## Distributed systems

| Concern | Tools | What I think about |
| :-- | :-- | :-- |
| **Event streaming** | Kafka | Partition keys and ordering, consumer groups and lag, idempotent consumers, retries and dead-letter topics |
| **Task queues** | RabbitMQ | Exchanges and routing, acknowledgements, prefetch limits, dead-letter queues |
| **Caching and coordination** | Redis | Cache-aside, expiry and invalidation, rate limiting, stampede protection |
| **Metrics and alerting** | Prometheus | Request rate, errors and latency, histograms, label cardinality, alerts on symptoms |
| **Dashboards** | Grafana | Service health, consumer lag, latency percentiles, tracking against SLOs |
| **Tracing** | OpenTelemetry | Context passed across services and queues, sampling, finding the slow hop |
| **Failure handling** | Patterns | Timeouts, backoff with jitter, circuit breakers, backpressure |

## Running in production

- **Delivery:** containers, CI/CD pipelines, rolling and canary releases, fast rollback
- **Data:** schema migrations without downtime, indexing, connection pooling, backups that get restored
- **Security:** OAuth and JWT, least privilege, secrets management, input validation, rate limits
- **Quality:** unit, integration and load tests, code review, runbooks and blameless postmortems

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

**Agentic and Gen AI**<br>
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white)
![OpenAI API](https://img.shields.io/badge/OpenAI_API-412991?style=flat-square)
![Amazon Bedrock](https://img.shields.io/badge/Amazon_Bedrock-01A88D?style=flat-square)
![RAG](https://img.shields.io/badge/RAG-0F766E?style=flat-square)
![pgvector](https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)

**Backend**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)

**Messaging and data**<br>
![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-FF4438?style=flat-square&logo=redis&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)

**Observability**<br>
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?style=flat-square&logo=opentelemetry&logoColor=white)

**Cloud and delivery**<br>
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)

**Frontend**<br>
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Redux](https://img.shields.io/badge/Redux-764ABC?style=flat-square&logo=redux&logoColor=white)
![TanStack Query](https://img.shields.io/badge/TanStack_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

**Testing and ML**<br>
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-C21325?style=flat-square&logo=jest&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)
