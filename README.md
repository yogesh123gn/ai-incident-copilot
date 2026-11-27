AI Incident Copilot
An evidence-driven, self-hosted AI SRE copilot for production incident investigation.

AI Incident Copilot is designed to turn monitoring alerts into structured incident investigations. It gathers relevant logs, metrics, distributed traces, deployment changes, and operational runbooks; uses retrieval-augmented generation (RAG) and LLM-based analysis to produce ranked root-cause hypotheses; and presents evidence-backed mitigation recommendations for an engineer to review.
Project status: Under development. This README describes the intended architecture and implementation roadmap. Features marked as planned are not yet available until they are implemented and tested.

Why this project?
Monitoring platforms can alert an engineering team that a service is unhealthy, but engineers still need to correlate telemetry, identify recent changes, inspect dependencies, consult runbooks, and determine what to do next.

AI Incident Copilot aims to reduce that investigation effort while keeping engineers in control. It does not treat an LLM response as ground truth: hypotheses should be linked to retrievable evidence, checked for unsupported claims, and presented with uncertainty when the available data is insufficient.
Project goals
- Evidence-first diagnosis: correlate logs, metrics, traces, deployment events, and operational knowledge.
- Explainable hypotheses: return a small set of ranked possible causes with supporting and contradicting evidence.
- Controlled AI: validate source references, handle insufficient evidence, and retain human approval for operational actions.
- Reliable event processing: tolerate webhook retries, Kafka redelivery, application restarts, and partial dependency outages.
- Self-hosted operation: keep telemetry and prompts within the deploying organization's environment by default.
- Measurable quality: evaluate diagnosis and retrieval against repeatable fault-injection scenarios.
High-level architecture
```mermaid
flowchart TB
    subgraph DEMO[Demo microservices]
        ORD[Orders service]
        PAY[Payments service]
        INV[Inventory service]
        DB[(Application database)]
        ORD --> PAY
        ORD --> INV
        PAY --> DB
        INV --> DB
    end

    subgraph OBS[Observability stack]
        PROM[Prometheus]
        AM[Alertmanager]
        ALLOY[Grafana Alloy]
        LOKI[Loki]
        OTEL[OpenTelemetry]
        TEMPO[Grafana Tempo]
    end

    ORD --> PROM
    PAY --> PROM
    INV --> PROM
    PROM --> AM
    ORD --> ALLOY
    PAY --> ALLOY
    INV --> ALLOY
    ALLOY --> LOKI
    ORD --> OTEL
    PAY --> OTEL
    INV --> OTEL
    OTEL --> TEMPO

    subgraph COPILOT[AI Incident Copilot - Spring Boot]
        WEBHOOK[Alert webhook]
        KAFKA[Kafka topics]
        INCIDENT[Incident lifecycle and deduplication]
        CONTEXT[Evidence context builder]
        RETRIEVE[Runbook and incident retrieval]
        INVESTIGATE[Investigator]
        VERIFY[Verifier and evidence checks]
        RANK[Hypothesis ranking]
        STORE[(PostgreSQL + pgvector)]
        API[REST API]
        WEBHOOK --> KAFKA --> INCIDENT --> CONTEXT
        CONTEXT --> RETRIEVE
        RETRIEVE --> INVESTIGATE --> VERIFY --> RANK --> STORE
        STORE --> API
    end

    AM --> WEBHOOK
    CONTEXT --> LOKI
    CONTEXT --> PROM
    CONTEXT --> TEMPO
    UI[React dashboard] --> API
    API --> UI
```
Investigation flow
1. Receive an alert: Alertmanager sends a webhook to the Copilot.
2. Normalize and enqueue: the webhook is authenticated, mapped to a common alert event, and published to Kafka.
3. Create or update an incident: the incident processor deduplicates repeated deliveries and tracks the incident lifecycle.
4. Collect evidence: the context builder queries relevant logs, metrics, traces, service dependencies, and recent deployment/configuration changes for a bounded time window.
5. Retrieve operational knowledge: relevant runbooks and approved historical incident records are retrieved from PostgreSQL/pgvector.
6. Generate hypotheses: an investigator model proposes a small number of possible root causes, with evidence for and against each.
7. Verify and rank: deterministic checks validate evidence references and data; a separate LLM critique checks for contradictions and unsupported conclusions. The system ranks the hypotheses and can report insufficient evidence.
8. Present findings: the dashboard displays the investigation, evidence references, recommended mitigations, and feedback controls. Operational changes require human approval.
Planned capabilities
Capability	Purpose	Initial approach
Alert ingestion	Receive monitoring alerts	Prometheus Alertmanager webhook
Incident lifecycle	Open, update, resolve, and deduplicate incidents	Spring Boot + PostgreSQL constraints
Event processing	Buffer and replay alert/change events	Apache Kafka
Log investigation	Retrieve relevant log lines and patterns	Grafana Loki API
Metric investigation	Inspect error rates, latency, and resource metrics	Prometheus HTTP API
Trace investigation	Follow requests across service boundaries	OpenTelemetry + Grafana Tempo
Change correlation	Relate incidents to deployments/config changes	Generic change-event API in v1
Runbook RAG	Retrieve operational procedures	Spring AI + embeddings + pgvector
AI investigation	Generate structured root-cause hypotheses	Spring AI and an OpenAI-compatible model endpoint
Verification	Check references, contradictions, and unsupported claims	Deterministic validators + verifier model
Resilience	Handle dependency/LLM failures	Resilience4j, retries, timeouts, fallbacks
Feedback	Record engineer feedback and curate incident memories	PostgreSQL-backed feedback workflow
Dashboard	Inspect incidents, evidence, and recommendations	React + TypeScript
Evaluation	Measure diagnosis and retrieval quality	Repeatable fault-injection benchmark


Technology stack
Area	Technology
Language	Java 21
Backend	Spring Boot 3.5.x
AI integration	Spring AI 1.1.x
API	Spring Web / REST
Messaging	Apache Kafka
Relational database	PostgreSQL 16
Vector search	pgvector
LLM runtime	Ollama or another explicitly configured OpenAI-compatible endpoint
Embeddings	Configurable embedding model (initial local option: nomic-embed-text)
Metrics and alerting	Prometheus + Alertmanager
Logs	Grafana Alloy + Loki
Tracing	OpenTelemetry + Grafana Tempo
Dashboards	Grafana for infrastructure; React + TypeScript for Copilot UI
Resilience	Resilience4j
Database migrations	Flyway
Testing	JUnit 5, Mockito, Testcontainers
Fault injection	Toxiproxy
Build	Maven
Containerization	Docker + Docker Compose
CI	GitHub Actions


The initial implementation is intentionally a modular monolith: one Spring Boot Copilot application with clear module boundaries and asynchronous Kafka processing. The demo services and observability components run as separate containers. This keeps the project achievable while still demonstrating event-driven architecture and distributed-systems engineering.
Repository structure
The repository is expected to evolve toward the following structure as implementation progresses:
ai-incident-copilot/
├── copilot-backend/
│   ├── src/main/java/.../connectors/   # Alert, log, metric, trace, LLM adapters
│   ├── src/main/java/.../intake/       # Webhooks and event normalization
│   ├── src/main/java/.../incident/     # Incident lifecycle and deduplication
│   ├── src/main/java/.../changes/      # Deployment/configuration events
│   ├── src/main/java/.../context/      # Evidence collection and redaction
│   ├── src/main/java/.../knowledge/    # Runbooks, embeddings, retrieval, memory
│   ├── src/main/java/.../copilot/      # Investigator, verifier, ranking, fallback
│   ├── src/main/java/.../evaluation/   # Benchmark runner and scoring
│   ├── src/main/java/.../security/     # Authentication, audit, retention
│   ├── src/main/java/.../api/          # REST controllers and DTOs
│   └── src/main/resources/db/migration/
├── copilot-frontend/                   # React + TypeScript dashboard
├── demo-environment/
│   ├── orders-service/
│   ├── payments-service/
│   ├── inventory-service/
│   ├── prometheus/
│   ├── alertmanager/
│   ├── loki/
│   ├── alloy/
│   ├── tempo/
│   └── toxiproxy/
├── runbooks/                           # Markdown operational runbooks
├── eval/
│   ├── cases/                          # Labeled fault scenarios
│   ├── expected-results/
│   └── reports/
├── docs/                               # Architecture and design documents
├── docker-compose.yml
├── copilot.example.yml
└── README.md
Getting started
The project is under development, so a complete end-to-end installation may not be available yet. The following describes the intended local development setup; exact commands will be added and verified as the corresponding components are implemented.
Prerequisites
- Java 21
- Maven (or the project Maven Wrapper, once committed)
- Docker Engine and Docker Compose plugin
- Node.js LTS and npm (for the dashboard)
- Git
- Sufficient memory for the demo services and observability stack
An optional local LLM setup can be provided using Ollama. Model selection should depend on available memory and CPU/GPU resources. A hosted model can be configured for development only when explicitly enabled; use synthetic telemetry for experiments involving external endpoints.
Planned local workflow
# 1. Clone the repository
git clone https://github.com/<your-github-username>/ai-incident-copilot.git
cd ai-incident-copilot

# 2. Copy the example configuration (once added)
cp copilot.example.yml copilot.yml

# 3. Start the local dependencies and demo environment (once Compose is implemented)
docker compose up -d

# 4. Build and test the backend (once the Maven project is added)
cd copilot-backend
./mvnw verify

# 5. Start the frontend (once the React application is added)
cd ../copilot-frontend
npm install
npm run dev
Do not commit real API keys, webhook secrets, passwords, or production telemetry. Keep local values in environment variables or an ignored local configuration file.
Configuration concept
The Copilot is intended to use connector interfaces and configuration rather than hard-code a company's service names or telemetry labels. The exact configuration schema will be finalized during implementation. An illustrative configuration may look like this:
alertSource:
  type: alertmanager
  serviceLabel: application

logSource:
  type: loki
  url: http://loki:3100
  lookback: 10m
  maxEntries: 300

metricSource:
  type: prometheus
  url: http://prometheus:9090

traceSource:
  type: tempo
  url: http://tempo:3200

llm:
  provider: openai-compatible
  baseUrl: http://ollama:11434
  chatModel: ${COPILOT_CHAT_MODEL}
  embeddingModel: ${COPILOT_EMBEDDING_MODEL}
  allowExternal: false

knowledge:
  runbookPath: /runbooks

privacy:
  retentionDays: 30
  redact:
    - email
    - ip
    - jwt
    - api-key

services:
  orders:
    dependsOn: [payments, inventory]
  payments:
    dependsOn: [postgres]
This is an example of the intended configuration shape, not a promise that every property is supported by the current code. Never place actual secrets in a committed YAML file.
Reliability and correctness principles
The system is designed around explicit failure handling:
- At-least-once delivery: Kafka consumers must tolerate redelivery. Stable event IDs, database unique constraints, and idempotent processing prevent duplicate database outcomes.
- Database/Kafka coordination: use a transactional outbox for events that must be published after a database transaction commits. Do not assume a PostgreSQL transaction and Kafka acknowledgement form one atomic transaction.
- Concurrent incident creation: enforce active-incident uniqueness in PostgreSQL and handle insert conflicts by loading the existing incident.
- Recoverable analysis: persist analysis work state so unfinished investigations can be retried after a restart.
- Partial evidence: an unavailable telemetry connector should be recorded as unavailable; investigation can continue with other sources.
- LLM failure: use bounded timeouts/retries and a circuit breaker. Fallback output must be labeled as fallback and must not claim a verified diagnosis.
- Citation validation: every evidence reference returned by a model must resolve to a source collected for that investigation.
- Safe knowledge lifecycle: incorrect generated incident memories can be quarantined after review. A canonical runbook should not be quarantined merely because one generated hypothesis was wrong.
- Human approval: v1 is read-only and suggest-only. It does not execute remediation actions.
Security and privacy
The initial self-hosted design aims to keep logs, prompts, analyses, and embeddings inside the deploying environment by default.

Planned controls include:
- Authenticated Alertmanager webhooks.
- API-key protection for the initial Copilot API/dashboard.
- Redaction of secrets and sensitive values before prompt construction.
- Explicit allowlisting of LLM endpoints; external model access disabled by default.
- Read-only credentials for Prometheus, Loki, and Tempo connectors.
- Audit records for investigations, model/prompt versions, feedback, and approved actions.
- Configurable data retention and deletion.
- Treat logs, traces, alerts, and retrieved documents as untrusted input to reduce prompt-injection risk.
A configuration flag alone is not a network security boundary. Deployments should also enforce outbound network restrictions at the container, host, or cluster level.
Evaluation strategy
A repeatable benchmark will be built from known fault-injection scenarios. The first target dataset contains 30 labeled cases: five primary fault types with six variations each. A separate holdout set should be added after the initial pipeline is stable.

Initial fault scenarios:
1. Database connection pool exhaustion.
2. Downstream service latency or timeout.
3. Database outage.
4. Regression introduced by a deployment.
5. Incorrect application configuration.
Metrics to report:
Metric	Meaning
Top-1 accuracy	Correct root cause ranked first
Top-3 accuracy	Correct root cause appears in the first three hypotheses
Runbook Recall@3	Expected runbook appears in the top three retrieved results
Citation validity	Evidence references resolve to real collected sources
Unsupported-claim rate	Claims that lack sufficient supporting evidence
Abstention quality	Whether the system appropriately reports insufficient evidence
Change attribution	Whether the relevant deployment/configuration change is identified
Verifier impact	Difference in results with and without the verifier stage
p95 investigation latency	Time from accepted alert to completed analysis
Cache efficiency	Reduction in LLM calls without reusing stale analyses


Results will be documented with the dataset size, model/configuration, test conditions, and known limitations. No accuracy or performance numbers are claimed until measured.
Development roadmap
- [ ] Foundation: domain notes, fault catalog, architecture, repository scaffold.
- [ ] Monitoring environment: demo services, Prometheus, Alertmanager, Loki, Alloy, Tempo, and Toxiproxy.
- [ ] Alert processing: webhook intake, Kafka, incident lifecycle, deduplication, outbox, and integration tests.
- [ ] Evidence collection: log, metric, trace, dependency, and deployment context.
- [ ] Knowledge retrieval: runbook loader, embeddings, pgvector, hybrid retrieval, and retrieval tests.
- [ ] AI investigation: structured hypotheses, evidence references, verifier, ranking, and abstention.
- [ ] Resilience and feedback: retries, circuit breaker, fallback, safe memory lifecycle, and caching.
- [ ] Dashboard and evaluation: incident UI, feedback, benchmark runner, and measured results.
- [ ] Packaging: Docker Compose quick start, CI, documentation, and container image.
- [ ] Stretch: Kubernetes/Helm, additional connectors, MCP, notifications, and approved remediation workflows.
Design decisions
Decision	Initial choice	Rationale
Application shape	Modular monolith	Clear boundaries without premature distributed deployment
Detection	Prometheus alert rules	Reuse an established alerting system
Alert transport	Kafka	Buffering, replay, and asynchronous processing
Logs	Loki, queried on demand	Avoid routing every log line through the Copilot
Metrics	Prometheus API	Query time-series evidence around an incident
Traces	OpenTelemetry + Tempo	Correlate request paths across services
Persistence	PostgreSQL + pgvector	Relational incident state and vector retrieval together
LLM integration	OpenAI-compatible provider interface	Support local inference and explicit opt-in alternatives
Investigation	Investigator + verifier	Separate hypothesis generation from challenge/validation
Remediation	Human-approved suggestions only	Keep v1 read-only and reduce operational risk
Distribution	Self-hosted Docker deployment	Keep company telemetry and prompts inside its environment


Contributing
Contributions, bug reports, design feedback, and ideas are welcome. Before submitting a pull request:
1. Open an issue describing the proposed change or bug.
2. Keep changes focused and include tests where appropriate.
3. Do not commit secrets, customer data, or real production telemetry.
4. Update documentation when behavior, configuration, or API contracts change.
5. Clearly identify any new external service or outbound network requirement.
Contribution instructions may be expanded as the project matures.
License
This project is intended to be released under the Apache License 2.0. See the LICENSE file for the applicable terms once it is added to the repository.
