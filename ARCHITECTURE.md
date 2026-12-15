# Awlawiya | Architecture

[Project overview](README.md) · [Source notebook](notebooks/Awlawiya.ipynb) · [Verification workflow](.github/workflows/workshop.yml)

## From a support ticket to a priority

FastAPI checks the input before scoring a ticket. At startup the service reads the model once, so a prediction can reuse the loaded model. The same prediction function can run in an HTTP request or in a unit test.

```mermaid
flowchart TD
    Request["POST /v1/predict"] --> Validate{"Valid ticket?"}
    Validate -->|No| Invalid["422 · Invalid input"]
    Validate -->|Yes| Ready{"Model loaded?"}
    Settings["MODEL_PATH or default"] --> Loader["Load model at startup"]
    Loader --> Ready
    Ready -->|No| Unavailable["503 · Model unavailable"]
    Ready -->|Yes| Score["Calculate score"]
    Score --> Rule{"Score ≥ 0.5?"}
    Rule -->|Yes| High["200 · high"]
    Rule -->|No| Normal["200 · normal"]
```

Both successful responses include the priority, score and model version. The service compares the raw score with 0.5 before formatting the response. It preserves the full score when rounding would move a value below 0.5 up to the cutoff.

| Generated file | Responsibility | Why it is separate |
| --- | --- | --- |
| `app/main.py` | Validates the request, manages startup and maps results to HTTP. | Keeps transport details out of the priority decision. |
| `app/domain.py` | Assigns `high` at or above 0.5 and `normal` below it. | A test can supply scores of 0.499 and 0.5 without starting a server. |
| `app/model_adapter.py` | Checks the model file and calculates a score from its weights. | A model change can leave the public request format intact. |
| `app/settings.py` | Resolves `MODEL_PATH`, defaulting to `model/priority.json`. | A test can simulate a missing file without editing an endpoint. |

### When the API is running but cannot predict

If the model fails to load, `GET /health` still returns `200` because the application is alive. Both `GET /ready` and a valid prediction request return `503`. A caller can wait or retry without mistaking a missing model for a low-priority ticket.

## Docker Compose request paths

```mermaid
flowchart TD
    Host["Host client on the runner"] --> Loopback["127.0.0.1:8081"]
    Loopback -->|Port forwarding| API["API container · Uvicorn on port 8000"]
    Smoke["Smoke container"] -->|"http://api:8000"| API
    API --> Check["GET /ready"]
    API --> Health["GET /health"]
    API --> Predict["POST /v1/predict"]
    Check --> Model["Loaded model"]
    Predict --> Model
```

The host publishes port `8081` on loopback so only local clients can use that binding. The smoke container reaches the API directly by its Compose service name, `api`, on port `8000`. Changing the host port leaves this internal address unchanged. Compose uses the default in `${API_PORT:-8081}` when the variable is unset or empty. The example file documents that value.

Both services use `awlawiya:workshop`. Its Dockerfile installs the pinned runtime dependencies during the build, copies the application and model into `/service` and sets the runtime user to `10001:10001`. The API starts Uvicorn. The smoke service overrides the image command to run `scripts/smoke.py`.

1. The API health check runs `scripts/smoke.py --ready-only` inside the API container. It checks `GET /ready` on `127.0.0.1:8000` and requires HTTP 200 with `status` equal to `ready`.
2. Compose declares `service_healthy` as the dependency for smoke. In Actions, `docker compose up --build --wait api` waits for readiness before the workflow starts the smoke command with `--no-deps`.
3. The full smoke test checks readiness, liveness and three prediction requests. It verifies both labels, the score range, the reported model version and rejection of an empty JSON object.

[Run 7](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49242311593) verified the [HTTP responses](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49242311593/job/151491567883#step:7:1) and the [live host binding and image title](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49242311593/job/151491567883#step:8:1) for [commit 7bf30b4](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/commit/7bf30b41a4e4843261be80943b69dd65e1f8e5d6).

## From the notebook to a verified build

The [notebook](notebooks/Awlawiya.ipynb) holds the marked source cells. [materialize.py](tools/materialize.py) writes the files selected by the stage. The workflow runs checks on those generated files. Keeping one source notebook avoids maintaining a second copy of the Python service by hand.

```mermaid
flowchart TD
    Drive["Editable Colab notebook"] -->|Save to GitHub| Commit["Workshop branch commit"]
    Commit --> Build["Extract marked files"]
    Build --> Compile["Compile Python source"]
    Compile --> Python["Run Python tests"]
    Python -->|Stage 1| Artifact["Stage artifact"]
    Python -->|Stage 2| Compose["Check Compose and HTTP"]
    Python -->|Stage 3| Quality["Ruff and mypy"]
    Quality --> Decision{"Reviewer acceptance recorded?"}
    Decision -->|No| Hold["Stop before Compose"]
    Decision -->|Yes| Compose
    Compose --> Artifact
    Artifact -->|Reviewed Stage 3 PR| Main["Merge and verify main"]
    Main --> Release["Tag and publish verified image"]
    Release --> Staging["Test image by digest"]
```

## Verified release

[PR #1](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/pull/1) records the AI review and the fix for score rounding near 0.5. The workflow checks the review decision in the generated `REVIEW.md`. [Run 22](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49500537897) verified the merged source on [main](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/commit/3d39656e823107e8b67c00972647b09b98602002).

[Release v1.0.0](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/releases/tag/v1.0.0) points to that same commit. The [publish job](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49503815924/job/152401599458) checked its ancestry, built the image from the verified artifact and pushed it to GHCR. A separate [staging job](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49503815924/job/152401905131) pulled the image by digest, waited for readiness, checked both priorities and an invalid request, then removed the container.

```text
ghcr.io/mohammedqh1/mohammed_alqahtani_sdaia_awlawiya@sha256:89633f5dc141898a3f3cd8d79247fdaffb4c5b1421d705694a3c3bd40831902a
```

The commit identifies the source, the digest identifies the container image, and `synthetic-lr-v1` identifies the weights used for each prediction. See the [release evidence](SUBMISSION.md) for the complete record.
