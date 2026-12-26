## Hi there 👋

<!--
**kumar-kundan02/kumar-kundan02** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->

# Kumar Kundan

**Software Architect | Distributed Systems & Enterprise GenAI Platforms**  
*12+ years architecting resilient, high-throughput cloud-native platforms, real-time event-driven backends, and agentic AI systems.*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-kumar--kundan02-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kumar-kundan02/)
[![Email](https://img.shields.io/badge/Email-kundan3633%40gmail.com-0078D4?style=for-the-badge&logo=microsoftoutlook&logoColor=white)](mailto:kundan3633@gmail.com)
[![Location](https://img.shields.io/badge/Location-Bangalore%2C%20India-gray?style=for-the-badge&logo=googlemaps&logoColor=white)](#)
[![Status](https://img.shields.io/badge/Open%20To-Architectural%20Consulting%20%7C%20Advisory%20%7C%20Contracts-2ea44f?style=for-the-badge)](#-consulting-freelance--advisory-services)

---

### 🏛️ Executive Summary

As an Enterprise Software Architect, my daily work centers on mission-critical industrial infrastructure and high-concurrency cloud platforms where consistency, sub-second latency, and zero data loss are non-negotiable.

Because my production contributions are proprietary enterprise intellectual property, this profile serves as an architectural portfolio outlining the **system design principles, architectural trade-offs, and proven production patterns** I have engineered over the past 12+ years.

- 🔭 **Core Specialization:** Large-scale distributed data streaming, resilient microservices (SAGA / Outbox), and production GenAI (MCP, Graph RAG).
- 💼 **Engagements:** Available for architectural advisory, scalability reviews, technical strategy, and consulting contracts.

---

### ⚙️ Architecture & Technical Arsenal

| Distributed Systems & EDA | Enterprise GenAI & Data Platforms | Cloud, Edge & Infrastructure |
| :--- | :--- | :--- |
| • **Event-Driven Architecture (EDA)**<br>• **Apache Kafka** & Azure Event Hubs<br>• **Apache Flink** & ClickHouse<br>• **Distributed SAGA** (MassTransit)<br>• **Transactional Outbox / Inbox**<br>• High Availability & Fault Tolerance | • **Model Context Protocol (MCP)**<br>• **Graph RAG** & pgvector<br>• **Hierarchical Chunking** (Parent-Child)<br>• **Semantic Caching** & Guardrails<br>• Spec-Driven AI (**SpecKit**)<br>• Tool Calling & Agentic Workflows | • **Microsoft Azure** (AKS, Service Bus, Cosmos)<br>• **Kubernetes**, Docker & Helm<br>• **Edge Ingestion** (Protobuf over mTLS)<br>• **SignalR**, WebRTC & Redis Cluster<br>• Envoy Proxy & Service Meshes<br>• Automated CI/CD Pipelines |

**Languages & Core Ecosystems:** C# / .NET Core, Python, Java, TypeScript, SQL, Go (Concepts)  
**Databases & Storage Engines:** PostgreSQL, Azure Cosmos DB, TimescaleDB, ClickHouse, Redis Cluster, MongoDB  

---

### 🏗️ Architectural Case Studies & Production Patterns

#### 1. High-Throughput Grid Telemetry & Fault Analysis Engine
* **Context:** Ingesting real-time streaming data across 200–500 digital substations and 8,000–20,000+ field Intelligent Electronic Devices (IEDs).
* **Architecture:** 
  * Distributed streaming backbone utilizing **Apache Kafka**, **Apache Flink**, and **ClickHouse**, handling **25K–65K events/sec** steady state with a **200K events/sec burst target**.
  * Decoupled multi-megabyte waveform analysis using the **Claim-Check Pattern** over Kafka and Blob Storage.
* **Measurable Impact:** Reduced post-fault oscillography diagnostic latency from **~4 hours to under 90 seconds** while compressing ~1.2 TB/day of telemetry by **>75%** using columnar encoding.

#### 2. Enterprise Graph RAG & Agentic Investigation Workflows
* **Context:** Disparate engineering documents, event logs, and oscillography data requiring contextualized retrieval and automated investigation.
* **Architecture:**
  * Dual-corpus **Graph RAG** platform spanning 15,000+ nodes using PostgreSQL (`pgvector`), coupled with hierarchical parent-child chunking and PageIndex document navigation.
  * Custom **Model Context Protocol (MCP)** server integrating Azure OpenAI tool calling with deterministic compliance policy engines.
* **Measurable Impact:** Slashed LLM token overhead by **60–70%** while increasing retrieval precision by **>40%**, automating compliance report preparation from hours to under 90 seconds (with human-in-the-loop review).

#### 3. Zero-Dual-Write Microservice Consistency at Scale
* **Context:** Multi-tenant enterprise clinical calibration platform serving 100,000+ healthcare professionals and field edge devices.
* **Architecture:**
  * Choreographed **Distributed SAGA** pattern using MassTransit and Azure Service Bus to govern multi-service device parameter updates.
  * Enforced **Transactional Outbox and Inbox patterns** via EF Core to eliminate dual-write vulnerabilities under partial network partitions.
  * Stateful edge device communication via **SignalR and WebRTC** backed by Redis.
* **Measurable Impact:** Handled **1M+ monthly device messages** across 5,000+ concurrent stateful sessions with **99.9% connection reliability** and 100% at-least-once delivery guarantees.

---

### 🤝 Consulting, Freelance & Advisory Services

I partner with technical founders, engineering executives, and distributed teams on:

1. **Architecture Scalability & Modernization:** Auditing existing systems, resolving distributed consistency/dual-write bottlenecks, and decomposing monolithic systems into event-driven backends.
2. **Enterprise GenAI & RAG Strategy:** Designing production-grade Model Context Protocol (MCP) integrations, Graph/Vector hybrid retrieval, and agentic workflows that minimize token costs.
3. **High-Throughput Streaming & Ingestion:** Building low-latency telemetry pipelines, edge-to-cloud communications, and columnar analytical engines.
4. **Technical Governance & System Design:** Authoring Architecture Decision Records (ADRs), establishing clean microservice boundaries, and mentoring backend leads.

---

### 📬 Connect & Collaborate

- **LinkedIn:** [linkedin.com/in/kumar-kundan02](https://www.linkedin.com/in/kumar-kundan02/)
- **Email:** [kundan3633@gmail.com](mailto:kundan3633@gmail.com)
- **Phone / WhatsApp:** +91-7057980530
- **Location:** Bangalore, India *(Open to Global Remote Engagements)*
