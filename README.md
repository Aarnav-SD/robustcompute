# RobustCompute

RobustCompute is a research project about selecting inference actions under changing resource and risk constraints. The application gives users a small chat workspace around that work. Its default experience is automatic routing; it does not ask users to understand research terminology.

## What works today

- Chat and conversation history are stored locally in SQLite.
- Settings can point the app at a RobustCompute orchestration service.
- Offline trace replay inspects existing project traces; it does not run new inference.
- A provider-neutral application boundary and an OpenAI-compatible provider building block are present.
- The application does **not** currently connect its provider building block to the research router. Live chat is therefore unavailable until the research team supplies the orchestration service described in [the integration contract](docs/inference-adapter.md). No answer is simulated.

## Run on Windows

```powershell
py -3.10 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements-app.txt
.\run_dashboard.ps1
```

Configure a remote orchestration service in Settings, or set `ROBUSTCOMPUTE_REMOTE_INFERENCE_URL` before starting the app. Credentials belong in environment variables and are not saved in the UI or database. See [Windows setup](docs/installation-windows.md).

## Navigation

- **Chat** — the intended user workspace; chat requires a configured service that advertises `automatic` and is unavailable by default.
- **Settings** — service endpoint and connection status.
- **Project research tools** — collapsed links inside Settings to stored application runs and replay.

The ordinary navigation shows only Chat and Settings. The research links are visually de-emphasized, not access-controlled; this local app has no sign-in or user roles.

See the [product audit](docs/product-audit.md), [architecture](docs/software-architecture.md), [API reference](docs/api.md), and [provider and routing integration contract](docs/inference-adapter.md) for scope and limitations.

## Interview preparation

See the [RobustCompute Interview Preparation guide](docs/interview-preparation/README.md) for a source walkthrough, architecture and research explanations, 100 interview questions, debugging scenarios, learning plans, and the [complete printable PDF](docs/interview-preparation/RobustCompute_Complete_Interview_Mastery.pdf).
