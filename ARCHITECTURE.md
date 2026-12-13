
# Enterprise GenAI Platform - Architecture

## 1. Overview

The Enterprise GenAI Platform is designed as a local-first,
provider-independent AI inference platform.

Its purpose is to provide secure, flexible and scalable
enterprise AI capabilities using local language models.

## 2. Current Architecture Components

### Client Layer
Sends requests to the backend through HTTP endpoints.

### API Layer
Implemented using FastAPI.

Responsibilities:
- Accept generation requests.
- Validate input.
- Provide health checks.
- List available models.
- Handle API errors.

### Model Router
Responsible for selecting the requested model and
checking whether it is available.

### Model Provider Interface
Defines a common contract for AI providers.

The interface supports:
- Generate
- Health check
- List models

### Ollama Provider
Communicates with the local Ollama API.

### Model Layer
Currently includes:
- Llama 3.2
- Qwen 2.5 7B

## 3. Request Data Flow

1. Client sends a POST request to /generate.
2. FastAPI validates the request.
3. ModelRouter selects the requested or default model.
4. ModelRouter checks model availability.
5. OllamaClient sends the prompt to Ollama.
6. Ollama executes local inference.
7. Generated output is returned through FastAPI.
8. Client receives the response.

## 4. Local-First Strategy

Local Ollama inference is the default execution path.

Benefits:
- Greater control over enterprise data.
- Reduced dependence on external AI services.
- Local execution without mandatory cloud API costs.
- Ability to operate without an external model provider.

Future extension:
A controlled cloud provider adapter may be added for
approved use cases requiring additional model capacity
or capabilities.

## 5. Planned Extensions

- Cloud model provider adapters.
- Hybrid keyword and vector retrieval.
- Enterprise document ingestion.
- Embedding generation and reranking.
- Source-grounded responses and citations.
- Role-based access control.
- Human-approved agent actions.
- Monitoring and evaluation.
- Docker deployment.

## 6. Current Security Considerations

- API binds to 127.0.0.1.
- No public network exposure is configured.
- Authentication and authorization are not implemented yet.
- Prompt injection defenses are planned.
- Sensitive data filtering and audit logging are planned.

## 7. Architecture Status

The current implementation provides a working local
inference foundation.

The architecture is designed to support additional
providers and enterprise capabilities in later modules.


##  Architecture Diagram

### A. Current Implemented Architecture

```mermaid
flowchart TD
    A[Client] --> B[FastAPI Application]
    B --> C[Request Validation]
    C --> D[Model Router]
    D --> E[Model Provider Interface]
    E --> F[Ollama Client]
    F --> G[Local LLM Models]
    G --> F
    F --> D
    D --> B
    B --> A
```

### B. Target Enterprise Architecture

The following represents the planned architecture.
Not every component has been implemented yet.

```mermaid
flowchart TD
    A[Enterprise Users] --> B[FastAPI API Gateway]
    B --> C[Authentication and RBAC]
    C --> D[Input Validation and Security]
    D --> E[Model Orchestration Router]

    E --> F[Routing Policy Engine]
    F --> G[Local Model Provider]
    F --> H[Approved Cloud Provider]

    G --> I[Ollama and Local LLMs]
    H --> J[External Cloud LLM API]

    K[Enterprise Documents] --> L[Document Ingestion]
    L --> M[Text Extraction and Chunking]
    M --> N[Embedding Generation]
    M --> O[BM25 Keyword Index]
    N --> P[Vector Database]
    O --> Q[Hybrid Retrieval]
    P --> Q
    Q --> R[Reranking]
    R --> E

    E --> S[Response Validation and Citations]
    S --> T[Audit Logs and Monitoring]
    T --> U[Enterprise Response]
```

### Architecture Implementation Status

| Component | Status |
|---|---|
| FastAPI API | Implemented |
| Request validation | Implemented |
| Provider-independent interface | Implemented |
| Ollama integration | Implemented |
| Local model inference | Implemented |
| Basic model selection | Implemented |
| Authentication and RBAC | Planned |
| Cloud provider integration | Planned |
| Document ingestion | Planned |
| Embeddings and vector database | Planned |
| BM25 hybrid retrieval | Planned |
| Reranking and citations | Planned |
| Audit logging and monitoring | Planned |
| Agent tool approval | Planned |



## Local-First and Controlled Cloud Routing Strategy

### 1. Local-First Inference

The platform uses local LLM inference as its default execution path.

- User prompts are routed to locally hosted models through Ollama.
- Enterprise data remains within the organization's controlled environment.
- Local inference reduces dependency on external AI providers.
- Model selection is handled through the provider-independent ModelRouter.
- Local inference is preferred for confidential and sensitive information.

### 2. Optional Cloud Inference

Cloud model providers may be integrated as optional inference backends.

Cloud routing must not happen automatically without policy approval.

Before a request is sent to a cloud provider, the platform should:

1. Identify the data classification of the request.
2. Check enterprise cloud usage policies.
3. Verify that the selected provider is allowlisted.
4. Check whether sensitive information must be redacted.
5. Verify required user or organizational approval.
6. Record the routing decision in audit logs.

### 3. Routing Decision Strategy

| Request Condition | Routing Decision |
|---|---|
| Normal enterprise request | Local model |
| Confidential information | Local model only |
| Cloud usage not approved | Local model |
| Approved non-sensitive request | Cloud model may be selected |
| Cloud provider unavailable | Return controlled error or use an approved local fallback |
| Unknown data classification | Local processing or reject pending policy |

### 4. Security Controls

- Cloud providers must be explicitly allowlisted.
- Sensitive information must not be transmitted without authorization.
- API credentials must be stored securely.
- Routing decisions must be auditable.
- Cloud failures must not trigger uncontrolled provider switching.
- Data classification and authorization must be enforced before external transmission.

### 5. Current Implementation Status

Currently implemented:
- Local Ollama inference.
- Provider-independent ModelProvider interface.
- ModelRouter abstraction.
- Basic model availability validation.

Not yet implemented:
- Cloud provider adapters.
- Data classification engine.
- Cloud routing policy engine.
- Sensitive information detection and redaction.
- Cloud credential management.
- Routing audit logs.

This strategy defines the intended enterprise behavior. It does not claim that cloud routing or these additional security controls are already operational.
