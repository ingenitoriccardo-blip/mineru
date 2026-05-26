# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

MinerU is a high-accuracy document parsing engine that converts PDF, DOCX, PPTX, XLSX, images, and web pages into structured Markdown/JSON. It supports a multi-backend architecture with pipeline (CPU/GPU), VLM (vision-language model), and hybrid processing modes.

**Current Version:** 3.1.15 | **Python:** 3.10–3.13 | **License:** MinerU Open Source License (Apache 2.0 based)

## Project Structure

### Core Backend Architecture

The parsing logic lives in `mineru/backend/` with four parallel tracks:

1. **Pipeline** (`backend/pipeline/`) — Fast, YOLO-based layout detection + OCR. CPU-compatible. Entry point: `pipeline_analyze.py::doc_analyze_streaming()` / `aio_doc_analyze()`.
2. **VLM** (`backend/vlm/`) — Vision-language model processing (default model: MinerU2.5-Pro-2604-1.2B). Supports vLLM, LMDeploy, MLX inference engines. Entry point: `vlm_analyze.py::doc_analyze()` / `aio_doc_analyze()`.
3. **Hybrid** (`backend/hybrid/`) — Combines pipeline layout detection with VLM content extraction. Requires `torch` (from `mineru[pipeline]`). Lazy-loaded via `importlib` to avoid hard dependency at import time.
4. **Office** (`backend/office/`) — Native parsers for DOCX, PPTX, XLSX using python-docx, pypptx-with-oxml, openpyxl. Separate from the PDF/image pipeline.

Each backend follows the same pattern: `*_analyze.py` → `*_model_output_to_middle_json.py` → `*_mkcontent.py` → output.

### CLI & API Layer (`mineru/cli/`)

- **`client.py`** — Main `mineru` CLI. Orchestrates local file processing via `asyncio`; spawns a temporary local API server if `--api-url` is not provided.
- **`fast_api.py`** — `mineru-api` FastAPI server; async task queue with configurable concurrency.
- **`router.py`** — `mineru-router` load balancer; routes across multiple service instances/GPUs.
- **`gradio_app.py`** — `mineru-gradio` web UI.
- **`vlm_server.py`** — VLM inference servers (`mineru-vllm-server`, `mineru-lmdeploy-server`, `mineru-openai-server`).
- **`common.py`** — Shared logic: backend selection, format routing, PDF-to-bytes conversion, `prepare_env()`.
- **`api_client.py`** — Client for the local/remote API; manages task submission and result streaming.
- **`api_protocol.py`** — Protocol types and concurrency defaults (`DEFAULT_MAX_CONCURRENT_REQUESTS`, `DEFAULT_PROCESSING_WINDOW_SIZE`).

### Output Pipeline

Each backend emits an intermediate `middle_json` structure, then `mkcontent` modules render the final output via `MakeMode`:

- `MakeMode.MM_MD` (`mm_markdown`) — Multimodal Markdown with image references
- `MakeMode.NLP_MD` (`nlp_markdown`) — Text-only Markdown optimized for NLP
- `MakeMode.CONTENT_LIST` (`content_list`) — Structured JSON array of blocks
- `MakeMode.CONTENT_LIST_V2` (`content_list_v2`) — Extended schema (code, algorithms, etc.)

Block/content types are defined in `mineru/utils/enum_class.py` (`BlockType`, `ContentType`, `ContentTypeV2`).

### Key Utilities (`mineru/utils/`)

- **`config_reader.py`** — Reads `mineru_config.yaml` (working dir or `~/.mineru/`)
- **`engine_utils.py`** — Selects VLM inference engine (vLLM / LMDeploy / MLX / direct)
- **`models_download_utils.py`** — Auto-downloads models from HuggingFace or ModelScope
- **`pdfium_guard.py`** — Thread-safe pypdfium2 access (pypdfium2 is not fully thread-safe)
- **`enum_class.py`** — All output mode and block type constants

## Development Workflow

### Installation

```bash
# Full install (vlm + pipeline + gradio + platform inference engine)
pip install -e ".[all]"

# Core install (vlm + pipeline + gradio, no platform-specific inference engine)
pip install -e ".[core]"

# With test dependencies
pip install -e ".[test]"
```

The `[all]` extra auto-selects the inference engine by platform: `vllm` on Linux, `lmdeploy` on Windows, `mlx` on macOS.

### Running Tests

Tests live in `tests/unittest/`. They are E2E tests that require downloaded models (~5GB) and validate parsing output against reference PDFs.

```bash
# Run E2E tests (pytest config in pyproject.toml auto-enables coverage)
pytest tests/unittest/test_e2e.py -v

# Run specific test function
pytest tests/unittest/test_e2e.py::test_pipeline_with_two_config -v

# Generate coverage report
coverage run -m pytest tests/unittest/test_e2e.py
coverage html  # output in htmlcov/
```

The `[tool.pytest.ini_options]` in `pyproject.toml` sets `addopts = "-s --cov=mineru --cov-report html"` — coverage is always collected.

### Common Commands

```bash
# Pre-download all models to cache (required before first run)
mineru-models-download

# Parse a file (default backend: hybrid-auto-engine)
mineru -p input.pdf -o ./output/

# Parse with explicit backend
mineru -p input.pdf -o ./output/ -b pipeline          # CPU-only, no GPU needed
mineru -p input.pdf -o ./output/ -b vlm-auto-engine   # local VLM
mineru -p input.pdf -o ./output/ -b hybrid-auto-engine # local pipeline+VLM (default)
mineru -p input.pdf -o ./output/ -b vlm-http-client -u http://localhost:30000

# Parse method (pipeline/hybrid backends only): auto | txt | ocr
mineru -p input.pdf -o ./output/ -b pipeline -m txt

# Start API server
mineru-api --host 0.0.0.0 --port 8000

# Start VLM inference server
mineru-vllm-server --host 0.0.0.0 --port 30000

# Load balancer (multi-GPU or distributed)
mineru-router --host 0.0.0.0 --port 8002 --local-gpus auto

# Web UI
mineru-gradio --server-name 0.0.0.0 --server-port 7860
```

### Configuration

Config file: `mineru_config.yaml` in working directory or `~/.mineru/`:
```yaml
device: cuda        # cpu | cuda | mps | rocm
model_source: huggingface  # huggingface | modelscope
processing_window_size: 64  # pages per batch window
max_concurrent_requests: 3
```

Environment variables that override config:
- `MINERU_DEVICE`, `MINERU_MODEL_SOURCE`, `MINERU_BACKEND`, `MINERU_LOG_LEVEL`

Enable debug logging: `MINERU_LOG_LEVEL=DEBUG mineru -p file.pdf -o output/`

### Docker

```bash
# Build locally
docker build -t mineru:dev -f docker/global/Dockerfile .

# Run CLI in container
docker run --rm --gpus all -v /data:/data mineru:dev mineru -p /data/input.pdf -o /data/output

# Docker Compose profiles: api, router, gradio
docker compose -f docker/compose.yaml --profile api up
docker compose -f docker/compose.yaml --profile api --profile router up
```

## Architecture Notes

### Backend Selection Logic

The CLI default is `hybrid-auto-engine`. Backend variants:
- `pipeline` — layout detection + OCR only, no VLM
- `vlm-auto-engine` / `hybrid-auto-engine` — local inference, requires GPU and models
- `vlm-http-client` / `hybrid-http-client` — delegates to a remote OpenAI-compatible server via `--url`; `hybrid-http-client` still requires local `torch` for pipeline layout detection

The `-m`/`--method` (auto/txt/ocr) option only applies to `pipeline` and `hybrid-*` backends.

### Thread Safety

- **VLM model singleton** — `vlm_analyze.py` uses `threading.RLock()` to guard model initialization
- **PDF rendering** — `pdfium_guard.py` wraps all pypdfium2 calls; pypdfium2 is not thread-safe
- **API server** — fully async via `asyncio`; task queue limits concurrency via `max_concurrent_requests`

### Model Management

- Models auto-download on first use to HuggingFace or ModelScope cache
- For China region or firewall environments: `MINERU_MODEL_SOURCE=modelscope`
- `mineru-models-download` pre-caches all models; run before offline/air-gapped use
- Hybrid backend lazy-loads via `importlib` — missing `torch` raises `HybridDependencyError` with actionable message

### CI

GitHub Actions workflows in `.github/workflows/`: `cli.yml` (CLI tests), `python-package.yml` (package build), `cla.yml` (CLA check). E2E tests have a 240-minute timeout due to model download + parsing time.
