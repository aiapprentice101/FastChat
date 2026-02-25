# AGENTS.md

## Cursor Cloud specific instructions

### Overview

FastChat (`fschat` v0.2.20) is an open platform for training, serving, and evaluating LLM-based chatbots. This is a fork with local modifications for 4-bit quantization support on Llama-2 models.

### Services

| Service | Port | Command |
|---|---|---|
| Controller | 21001 | `python3 -m fastchat.serve.controller` |
| Model Worker | 21002 | `python3 -m fastchat.serve.model_worker --model-path <path> --device cpu --port 21002 --worker http://localhost:21002` |
| OpenAI API Server | 8000 | `python3 -m fastchat.serve.openai_api_server` |
| Gradio Web UI | 7860 | `python3 -m fastchat.serve.gradio_web_server` |

Start order: Controller first, then Model Worker, then API Server / Gradio Web UI.

### Key caveats

- **Model worker 4-bit modification**: `fastchat/serve/model_worker.py` has been modified to hardcode `LlamaTokenizer` and `load_in_4bit=True`. This means the model worker requires a Llama-compatible model and GPU with `bitsandbytes` installed. The original `load_model()` call is commented out (lines 201-209). To use non-Llama models or CPU-only inference, the original code path would need to be restored.
- **pylint incompatibility**: The pinned `pylint==2.8.2` (in `pyproject.toml` dev deps) is incompatible with Python 3.12 due to `formatargspec` removal. `black --check` works fine.
- **Lint command**: `black --check fastchat/` — one file (`model_worker.py`) has pre-existing formatting drift.
- **No automated test suite**: Tests in `tests/` require GPU-loaded models to run (e.g., `test_openai_api.py` requires a running model worker with real models). There are no unit tests that can run without a model.
- **PATH**: User-installed Python scripts go to `/home/ubuntu/.local/bin` — ensure this is on `PATH`.
