# Enterprise Translation Platform — Architecture

## 1. Overview

The Enterprise Translation Platform provides a unified service for translating content across multiple formats — plain text, documents (PDF, DOCX, PPTX, XLSX), and audio/video — into 100+ languages. It supports **Custom Translator** models trained on domain-specific parallel corpora (e.g., legal, medical, financial) to deliver higher-quality translations than the generic baseline. It is built entirely on Azure-managed services to maximize scalability, security, and operational simplicity.

---

## 2. Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                              Client Applications                                │
│         Web App (React/Angular)  ·  Mobile  ·  REST API Consumers               │
└───────────────────────────────────┬─────────────────────────────────────────────┘
                                    │
                                    ▼
                    ┌───────────────────────────────┐
                    │   Azure Front Door (CDN/WAF)  │
                    └───────────────┬───────────────┘
                                    │
                                    ▼
                    ┌───────────────────────────────┐
                    │  Azure API Management (APIM)  │
                    │  • Rate limiting & throttling  │
                    │  • OAuth 2.0 token validation  │
                    │  • Request routing & policies  │
                    └───────────────┬───────────────┘
                                    │
                    ┌───────────────┼───────────────┐
                    │               │               │
                    ▼               ▼               ▼
          ┌─────────────┐ ┌─────────────┐ ┌─────────────────┐
          │  Text API    │ │ Document API│ │  Audio/Video API│
          │  (Cont.Apps) │ │ (Cont.Apps) │ │  (Cont.Apps)    │
          └──────┬──────┘ └──────┬──────┘ └────────┬────────┘
                 │               │                  │
       ┌─────────┘    ┌─────────┘         ┌────────┘
       ▼              ▼                   ▼
┌────────────┐ ┌─────────────┐   ┌──────────────────┐
│  Azure     │ │ Azure       │   │ Azure Speech     │
│ Translator │ │ Translator  │   │ Services         │
│ Text API   │ │ Document    │   │ • Speech-to-Text │
│ (+ Custom  │ │ Translation │   │ • Text-to-Speech │
│  Models)   │ │ (+ Custom)  │   │                  │
└────────────┘ └──────┬──────┘   └────────┬─────────┘
                      │                   │
                      ▼                   ▼
               ┌─────────────┐    ┌─────────────┐
               │ Azure Blob  │    │ Azure       │
               │ Storage     │◄───│ Translator  │
               │ (Documents) │    │ Text API    │
               └─────────────┘    └─────────────┘

     ┌──────────────────────────────────────────────────┐
     │            Shared Infrastructure                  │
     │                                                   │
     │  ┌──────────────┐  ┌──────────────────────────┐  │
     │  │ Azure        │  │ Azure Service Bus        │  │
     │  │ Cosmos DB    │  │ • Job queues             │  │
     │  │ • Jobs       │  │ • Dead-letter handling   │  │
     │  │ • History    │  │ • Event-driven triggers  │  │
     │  │ • Glossaries │  └──────────────────────────┘  │
     │  │ • Custom     │                                 │
     │  │   Models meta│  ┌──────────────────────────┐  │
     │  └──────────────┘  │ Custom Translator        │  │
     │                    │ • Domain-specific models  │  │
     │                    │ • Training data (Blob)    │  │
     │                    │ • Model versioning        │  │
     │                    └──────────────────────────┘  │
     │                                                   │
     │  ┌──────────────┐  ┌──────────────────────────┐  │
     │  │ Azure Key    │  │ Azure Monitor            │  │
     │  │ Vault        │  │ • Application Insights   │  │
     │  │ • Secrets    │  │ • Log Analytics          │  │
     │  │ • Keys       │  │ • Alerts & Dashboards    │  │
     │  └──────────────┘  └──────────────────────────┘  │
     │                                                   │
     │  ┌──────────────┐  ┌──────────────────────────┐  │
     │  │ Microsoft    │  │ Azure Functions          │  │
     │  │ Entra ID     │  │ • Async job processor    │  │
     │  │ • AuthN/AuthZ│  │ • Notifications          │  │
     │  │ • RBAC       │  │ • Glossary management    │  │
     │  └──────────────┘  └──────────────────────────┘  │
     └──────────────────────────────────────────────────┘
```

---

## 3. Translation Flows

### 3.1 Text Translation (Synchronous)

```
Client ──► APIM ──► Text API (Container Apps) ──► Azure Translator Text API ──► Response
```

1. Client sends a JSON payload (`{ text, sourceLang, targetLangs, customModelCategory? }`).
2. APIM validates the OAuth 2.0 token and applies rate-limiting.
3. The Text API microservice calls **Azure Translator Text API** (up to 50 000 characters per request). If a `customModelCategory` is specified, the request includes the `category` parameter pointing to the tenant's trained **Custom Translator** model; otherwise the generic model is used.
4. The translated result is returned synchronously.
5. The request is logged to **Cosmos DB** (translation history) and **Application Insights**.

### 3.2 Document Translation (Asynchronous)

```
Client ──► APIM ──► Document API ──► Service Bus Queue
                                           │
                            Azure Functions ◄┘
                                │
                                ▼
                    Azure Translator Document Translation
                      (Blob → Translate → Blob)
                                │
                                ▼
                          Cosmos DB (status update)
                                │
                          Notification (SignalR / webhook)
```

1. Client uploads a document (PDF, DOCX, PPTX, XLSX, HTML, etc.) via the Document API.
2. The file is stored in **Azure Blob Storage** (source container).
3. A job message is placed on **Azure Service Bus**.
4. An **Azure Function** (Service Bus trigger) initiates **Azure Translator Document Translation**, pointing to the source and target Blob containers. If the job specifies a custom model category, the Function includes the `category` parameter so the Document Translation service uses the tenant's **Custom Translator** model.
5. Azure Translator processes the document asynchronously, preserving the original layout and formatting.
6. On completion the Function updates job status in **Cosmos DB** and notifies the client via **Azure SignalR Service** or a webhook callback.
7. The client retrieves the translated document from Blob Storage using a time-limited SAS URI.

### 3.3 Audio/Video Translation (Asynchronous)

```
Client ──► APIM ──► Audio API ──► Service Bus Queue
                                        │
                         Azure Functions ◄┘
                              │
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
     Speech-to-Text    Translator Text   Text-to-Speech
     (transcribe)      (translate)       (synthesize)
              │               │               │
              └───────┬───────┘               │
                      ▼                       ▼
               Translated Text         Audio Output (Blob)
```

1. Client uploads an audio or video file via the Audio API.
2. The file is stored in **Blob Storage** and a job is enqueued on **Service Bus**.
3. An **Azure Function** orchestrates a three-step pipeline:
   - **Azure Speech-to-Text** — transcribes the source audio to text (with timestamps).
   - **Azure Translator Text API** — translates the transcript (custom model used when specified).
   - **Azure Text-to-Speech** — synthesizes the translated text into audio using a neural voice for the target language.
4. Outputs (transcript, translated text, translated audio) are stored in **Blob Storage**.
5. Job status is persisted to **Cosmos DB**; client is notified.

---

## 4. Core Azure Services

| Service | Purpose |
|---|---|
| **Azure Translator — Text** | Real-time text translation, language detection, transliteration, dictionary lookup. Supports custom model `category` parameter. |
| **Azure Translator — Document Translation** | Batch translation of documents (PDF, DOCX, PPTX, XLSX, HTML, etc.) preserving layout. Supports custom model `category` parameter. |
| **Azure Custom Translator** | Train, evaluate, and publish domain-specific translation models using parallel corpora. Models are referenced via a category ID in Text and Document Translation APIs. |
| **Azure AI Speech — Speech-to-Text** | Transcription of audio/video to text with language identification. |
| **Azure AI Speech — Text-to-Speech** | Neural voice synthesis of translated text in 100+ voices/languages. |
| **Azure Container Apps** | Hosts the API microservices (auto-scaling, KEDA-driven). |
| **Azure Functions** | Event-driven processors for async translation jobs (Service Bus triggers). |
| **Azure API Management** | Unified gateway — authentication, rate limiting, routing, analytics. |
| **Azure Front Door** | Global load balancing, CDN caching for static assets, WAF protection. |
| **Azure Blob Storage** | Stores source and translated documents, audio files, and temporary artifacts. |
| **Azure Cosmos DB (NoSQL)** | Translation job metadata, user translation history, custom glossaries. |
| **Azure Service Bus** | Reliable message queuing for async job processing with dead-letter support. |
| **Azure SignalR Service** | Real-time push notifications to web/mobile clients on job completion. |
| **Microsoft Entra ID** | Authentication (OAuth 2.0 / OIDC), RBAC, managed identities. |
| **Azure Key Vault** | Centralized secret and key management for API keys and connection strings. |
| **Azure Monitor + Application Insights** | Distributed tracing, metrics, log analytics, alerting, and dashboards. |

---

## 5. Data Model (Cosmos DB)

### 5.1 Translation Jobs

```json
{
  "id": "job-abc123",
  "partitionKey": "tenant-001",
  "userId": "user@contoso.com",
  "type": "document | text | audio",
  "status": "queued | processing | completed | failed",
  "sourceLanguage": "en",
  "targetLanguages": ["de", "fr", "ja"],
  "input": {
    "blobUri": "https://...blob.core.windows.net/source/report.docx",
    "characterCount": 42500
  },
  "outputs": [
    {
      "language": "de",
      "blobUri": "https://...blob.core.windows.net/translated/report-de.docx"
    }
  ],
  "createdAt": "2026-03-11T10:00:00Z",
  "completedAt": "2026-03-11T10:02:34Z",
  "customModel": {
    "categoryId": "a]1b2c3d4-legal-en-de",
    "name": "Legal EN→DE v3"
  },
  "error": null,
  "ttl": 7776000
}
```

### 5.2 Custom Translation Models

```json
{
  "id": "model-legal-en-de-v3",
  "partitionKey": "tenant-001",
  "name": "Legal EN→DE v3",
  "categoryId": "a1b2c3d4-legal-en-de",
  "domain": "legal",
  "languagePair": { "source": "en", "target": "de" },
  "status": "published | training | failed",
  "bleuScore": 62.4,
  "baselineBleuScore": 48.1,
  "trainingSentences": 185000,
  "tuningSentences": 5000,
  "testingSentences": 5000,
  "trainingDataBlobPrefix": "training-data/tenant-001/legal-en-de-v3/",
  "publishedAt": "2026-02-20T14:30:00Z",
  "createdAt": "2026-02-18T09:00:00Z",
  "version": 3,
  "isDefault": true
}
```

### 5.3 Custom Glossaries

```json
{
  "id": "glossary-xyz",
  "partitionKey": "tenant-001",
  "name": "Legal Terms",
  "languagePair": { "source": "en", "target": "de" },
  "entries": [
    { "source": "indemnity", "target": "Entschädigung" },
    { "source": "liability", "target": "Haftung" }
  ]
}
```

---

## 6. Security Architecture

```
                         ┌─────────────┐
                         │ Entra ID    │
                         │ (OAuth 2.0) │
                         └──────┬──────┘
                                │ Token validation
                                ▼
┌──────────┐  mTLS   ┌──────────────┐  Managed Identity  ┌────────────────┐
│  Client  │ ──────► │    APIM      │ ──────────────────► │ Azure Services │
└──────────┘         └──────────────┘                     │ (Translator,   │
                                                          │  Storage, etc.)│
                                                          └────────┬───────┘
                                                                   │
                                                          ┌────────▼───────┐
                                                          │  Azure Key     │
                                                          │  Vault         │
                                                          └────────────────┘
```

| Layer | Controls |
|---|---|
| **Network** | Azure Front Door WAF, VNet integration for Container Apps and Functions, private endpoints for Storage/Cosmos DB/Service Bus. |
| **Identity** | Microsoft Entra ID for user authentication. Managed identities for all service-to-service communication (zero stored credentials). |
| **Data** | Encryption at rest (platform-managed or customer-managed keys via Key Vault), TLS 1.2+ in transit. |
| **Access Control** | Azure RBAC for operations; application-level tenant isolation via partition keys in Cosmos DB. |
| **Secrets** | All API keys and connection strings stored in Azure Key Vault; referenced via Key Vault references in Container Apps/Functions. |
| **Compliance** | Audit logs via Azure Monitor Diagnostic Settings; Azure Policy for guardrails; data residency via regional deployments. |

---

## 7. Multi-Tenancy

The platform supports multi-tenant isolation using:

- **Tenant ID as Cosmos DB partition key** — data is logically isolated per tenant.
- **APIM subscription keys** — per-tenant usage tracking and rate limiting.
- **Blob Storage** — tenant-scoped virtual directories or separate containers.
- **Entra ID app roles** — `Tenant.Admin`, `Tenant.User`, `Platform.Admin`.
- **Quota enforcement** — per-tenant character/document/minute budgets tracked in Cosmos DB and enforced at the API layer.
- **Custom models** — each tenant trains and publishes models under their own Custom Translator workspace; category IDs are scoped per tenant.

---

## 8. Custom Translation Models

### 8.1 Overview

**Azure Custom Translator** enables tenants to build neural translation models fine-tuned on their domain-specific parallel data (e.g., legal contracts, medical records, financial reports). Custom models are used by both the Text Translation and Document Translation APIs via the `category` parameter — no code changes are needed to switch between generic and custom models.

### 8.2 Model Lifecycle

```
┌────────────┐     ┌────────────┐     ┌────────────┐     ┌────────────┐
│  Upload    │────►│  Train     │────►│  Evaluate  │────►│  Publish   │
│  Parallel  │     │  Model     │     │  BLEU      │     │  (category │
│  Corpora   │     │  (Custom   │     │  Score     │     │   ID)      │
│  (Blob)    │     │  Translator│     │  Review    │     │            │
└────────────┘     └────────────┘     └────────────┘     └────────────┘
       │                                    │                   │
       ▼                                    ▼                   ▼
  Blob Storage                     Cosmos DB (metrics)   Text & Document
  (training data)                                        Translation APIs
```

### 8.3 Training Data Management

| Artifact | Storage | Format |
|---|---|---|
| Parallel sentence pairs | Blob Storage (`training-data/{tenantId}/{modelId}/`) | TMX, XLIFF, tab-delimited TXT, ZIP of aligned files |
| Tuning set | Blob Storage (same prefix) | Same formats (auto-split if not provided) |
| Testing set | Blob Storage (same prefix) | Same formats |
| Published model reference | Cosmos DB (`customModels` container) | JSON document with `categoryId` |

### 8.4 Integration Points

- **Text Translation API** — pass `category={categoryId}` in the request to route through the custom model. Falls back to the generic model if the category is invalid or unpublished.
- **Document Translation API** — include `category` in the translation request body. Each target language can specify a different custom model category.
- **Glossaries + Custom Models** — glossaries and custom models can be combined: the custom model handles domain-adapted translation while the glossary enforces specific term overrides.

### 8.5 Model Management API

The platform exposes a Model Management API (hosted on Container Apps) that wraps the Custom Translator REST API:

| Endpoint | Description |
|---|---|
| `POST /models` | Create a new model — upload training data to Blob, initiate training via Custom Translator API. |
| `GET /models` | List all models for the tenant (with BLEU scores, status, versions). |
| `GET /models/{id}` | Get model details including training metrics and evaluation results. |
| `POST /models/{id}/publish` | Publish a trained model, making it available via its `categoryId`. |
| `POST /models/{id}/unpublish` | Unpublish a model (translations fall back to generic). |
| `DELETE /models/{id}` | Delete a model and its training data. |
| `PUT /models/{id}/default` | Set a model as the tenant's default for a language pair. |

### 8.6 Quality Assurance

- **BLEU score comparison** — every trained model is evaluated against a held-out test set; the BLEU score is compared to the generic baseline. Models are only recommended for publishing if they exceed the baseline by ≥ 2 points.
- **A/B testing** — the platform can route a percentage of traffic through the custom model while the rest uses the baseline, comparing quality via user feedback ratings stored in Cosmos DB.
- **Version history** — all model versions are retained in Cosmos DB. Tenants can roll back to a previous version by re-publishing it.

---

## 9. Scalability & Performance

| Concern | Approach |
|---|---|
| **Text translation latency** | Synchronous calls to Translator Text API (~50–200 ms p95). Container Apps KEDA auto-scale on HTTP concurrency. |
| **Document throughput** | Azure Translator Document Translation handles batch parallelism natively. Service Bus partitioned queues distribute work across Function instances. |
| **Audio pipeline** | Azure Functions Durable Functions fan-out/fan-in pattern processes speech segments in parallel. |
| **Global reach** | Azure Front Door routes to the nearest regional deployment. Translator and Speech are deployed to multiple Azure regions. |
| **Burst handling** | Service Bus acts as a shock absorber; Function Apps scale out based on queue depth (KEDA / consumption plan). |
| **Cold start mitigation** | Container Apps min replicas = 1 for APIs; Functions Premium plan with pre-warmed instances for critical paths. |

---

## 10. Observability

```
Container Apps / Functions
        │
        │  OpenTelemetry SDK
        ▼
Application Insights ──► Log Analytics Workspace
        │                        │
        ├── Live Metrics         ├── KQL Dashboards
        ├── Distributed Traces   ├── Workbooks
        ├── Dependency Map        └── Alerts (Action Groups)
        └── Availability Tests
```

**Key Metrics & Alerts:**

| Metric | Alert Threshold |
|---|---|
| Translation job failure rate | > 5 % over 5 min |
| Text API p95 latency | > 500 ms |
| Service Bus dead-letter queue depth | > 0 |
| Cosmos DB RU consumption | > 80 % of provisioned |
| Blob Storage egress | Anomaly detection |
| Function execution errors | > 1 % over 15 min |

---

## 11. Cost Optimization

- **Azure Translator** — S1 tier with committed-use pricing for predictable volumes; pay-as-you-go for bursts. Custom Translator training is billed per training sentence pair; published models incur no extra inference cost beyond standard Text/Document Translation pricing.
- **Cosmos DB** — Autoscale throughput with a configured max RU/s; TTL on job records to limit storage growth.
- **Blob Storage** — Hot tier for active documents; lifecycle policy moves translated outputs to Cool after 30 days and Archive after 90 days.
- **Container Apps** — Scale-to-zero for non-production environments; consumption-based billing.
- **Functions** — Consumption plan for sporadic workloads; Premium plan only for latency-sensitive paths.
- **Reserved Instances** — 1-year reservations for Cosmos DB and any always-on Container Apps environments.

---

## 12. Deployment & DevOps

```
GitHub Repo
    │
    ├── /src              API microservices (C# / Python / TypeScript)
    ├── /infra             Bicep modules (all Azure resources)
    ├── /tests             Integration & load tests
    └── azure.yaml         Azure Developer CLI manifest

CI/CD: GitHub Actions
    ├── PR  → lint + unit tests + Bicep what-if
    └── main → azd deploy (infra + code) → smoke tests → production slot swap
```

- **Infrastructure as Code** — Bicep modules for all resources, deployed via Azure Developer CLI (`azd`).
- **Environments** — `dev`, `staging`, `production` — each with its own resource group and configuration.
- **Slot deployments** — Container Apps revisions and App Service slots for zero-downtime releases.
- **Load testing** — Azure Load Testing validates throughput targets before production promotion.

---

## 13. Regional Deployment

For compliance and latency, the platform deploys to multiple Azure regions:

| Region | Purpose |
|---|---|
| **West Europe** | Primary for EU customers; data residency compliance. |
| **East US** | Primary for North American customers. |
| **Southeast Asia** | Low-latency access for APAC customers. |

Azure Front Door routes traffic to the nearest healthy region. Cosmos DB multi-region writes ensure job state is available across regions. Blob Storage uses GRS for durability; translated outputs are read from the local replica.

---

## 14. Supported Formats

| Category | Formats |
|---|---|
| **Text** | Plain text, HTML, Markdown |
| **Documents** | PDF, DOCX, PPTX, XLSX, XLF/XLIFF, TSV, TXT, HTML, MHTML, MSG, RTF |
| **Audio** | WAV, MP3, OGG, FLAC, WMA |
| **Video** | MP4, WebM (audio track extracted for translation) |
| **Subtitles** | SRT, VTT (translate subtitle text, preserve timing) |
