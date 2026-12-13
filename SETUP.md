# Enterprise GenAI Platform - Setup Documentation

## 1. Project Overview

This project implements the initial local inference layer of a local-first enterprise Generative AI platform using Python, FastAPI, and Ollama.

The objective is to provide private local LLM inference through a provider-independent architecture, with a foundation for future enterprise capabilities.

**Current implementation:** Local model inference API, model selection, health checks, and automated tests.

**Planned capabilities:** Enterprise RAG, cloud model routing, authentication, RBAC, security controls, and agent workflows.

## 2. Hardware Environment

- Operating System: Windows 11
- Processor: Intel Core Ultra 9
- RAM: 32 GB LPDDR5
- GPU: Intel Arc Integrated Graphics
- NPU: Intel AI Boost

## 3. Software Environment

| Component | Version |
|---|---|
| Python | 3.14.10 |
| Ollama | 0.40.21 |
| FastAPI | 0.167.0 |
| Uvicorn | 0.56.0 |
| HTTPX | 0.29.0 |
| Pytest | 9.2.0 |

The project uses a Python virtual environment named `.venv`.

## 4. Local Models

The following models were downloaded and evaluated:

| Model | Parameters | Quantization |
|---|---:|---|
| Llama 3.2 | 3.2B | Q4_K_M |
| Qwen 2.5 | 7B | Q4_K_M |
| Qwen 2.5 | 3B | Q4_K_M |
| Qwen 2.5 | 3B | FP16 |

All models were evaluated using local CPU inference. The tested configurations used a runtime context length of 4096 tokens.

Model availability can be checked with:

```powershell
ollama list
```

## 5. Environment Setup

Open PowerShell in the project directory:

```powershell
cd "C:\Users\sankaralingam m\OneDrive\Desktop\enterprise-genai-platform"
```

Activate the virtual environment:

```powershell
.\.venv\Scripts\Activate.ps1
```

If creating a fresh environment, use:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Install the required packages:

```powershell
python -m pip install fastapi==0.167.0 uvicorn==0.56.0 httpx==0.29.0 pytest==9.2.0
```

## 6. Ollama Setup

Install Ollama for Windows and ensure its local service is running.

Check the installation:

```powershell
ollama --version
```

Check available models:

```powershell
ollama list
```

If setting up the environment from scratch, download the evaluated models:

```powershell
ollama pull llama3.2:latest
ollama pull qwen2.5:7b
ollama pull qwen2.5:3b
ollama pull qwen2.5:3b-instruct-fp16
```

The Ollama API is expected at:

`http://localhost:11434`

## 7. Start the FastAPI Application

Activate the virtual environment and start the API:

```powershell
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
```

Keep the server terminal open while using the API.

Application address:

`http://127.0.0.1:8000`

Interactive API documentation:

`http://127.0.0.1:8000/docs`

## 8. API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | API status |
| GET | `/health` | Ollama health check |
| GET | `/models` | List available models |
| POST | `/generate` | Generate a model response |

Example generation request:

```json
{
  "prompt": "Explain enterprise AI model orchestration.",
  "model": "llama3.2:latest"
}
```

The model field is optional. When omitted, the configured default model is used.

## 9. Benchmarking

Run the model comparison benchmark:

```powershell
python benchmarks/benchmark_models.py
```

Results:

`benchmarks/benchmark_results.json`

Run the quantization comparison benchmark:

```powershell
python benchmarks/benchmark_quantization.py
```

Results:

`benchmarks/quantization_results.json`

The benchmark report is available at:

`benchmarks/benchmark_report.md`

Benchmark measurements are hardware- and runtime-dependent. The experiments use a limited number of runs and should not be interpreted as universal performance guarantees.

## 10. Automated Testing

Run the automated test suite:

```powershell
python -m pytest tests/ -v
```

Latest verified result:

**7 tests passed.**

The test suite covers API status, health checks, model listing, generation, empty prompt validation, and unavailable model handling.

A non-blocking Starlette deprecation warning was observed during testing.

## 11. Architecture and Security Documentation

Additional project documentation:

- `ARCHITECTURE.md` — Implemented architecture, planned enterprise architecture, and model-routing strategy.
- `THREAT_MODEL.md` — Security threats, planned controls, and current implementation limitations.
- `benchmarks/benchmark_report.md` — Model comparison and quantization results.

## 12. Security Limitations

The API currently binds to `127.0.0.1` and is intended for local development.

The current implementation does not include:

- Authentication or role-based access control.
- Prompt injection detection.
- Sensitive information detection or redaction.
- Cloud provider routing and enforcement policies.
- Enterprise document permissions.
- Agent action approval workflows.

Local inference reduces the need to transmit prompts to external model providers, but does not eliminate local security risks.

This implementation is a development foundation and is not production-ready.