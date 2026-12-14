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

Both successful responses include the priority, score and model version.

| Generated file | Responsibility | Why it is separate |
| --- | --- | --- |
| `app/main.py` | Validates the request, manages startup and maps results to HTTP. | Keeps transport details out of the priority decision. |
| `app/domain.py` | Assigns `high` at or above 0.5 and `normal` below it. | A test can supply scores of 0.499 and 0.5 without starting a server. |
| `app/model_adapter.py` | Checks the model file and calculates a score from its weights. | A model change can leave the public request format intact. |
| `app/settings.py` | Resolves `MODEL_PATH`, defaulting to `model/priority.json`. | A test can simulate a missing file without editing an endpoint. |

### When the API is running but cannot predict

If the model fails to load, `GET /health` still returns `200` because the application is alive. Both `GET /ready` and a valid prediction request return `503`. A caller can wait or retry without mistaking a missing model for a low-priority ticket.

## From the notebook to a verified build

The [notebook](notebooks/Awlawiya.ipynb) holds the marked source cells. [materialize.py](tools/materialize.py) writes the files selected by the stage. The workflow runs checks on those generated files. Keeping one source notebook avoids maintaining a second copy of the Python service by hand.

```mermaid
flowchart TD
    Drive["Editable Colab notebook"] -->|Save to GitHub| Commit["Workshop branch commit"]
    Commit --> Build["Extract marked files"]
    Build --> Python["Run Python tests"]
    Python -->|Stage 1| Artifact["Stage artifact"]
    Python -->|Stage 2| Compose["Check Compose and HTTP"]
    Python -->|Stage 3| Quality["Check code and review record"]
    Quality --> Compose
    Compose --> Artifact
    Artifact -->|Approved Stage 3 PR| Main["Merge and verify main"]
    Main --> Release["Tag and publish verified image"]
    Release --> Staging["Test image by digest"]
```

The diagram includes planned delivery steps. Stage 3 requires a peer or instructor to review the pull request. After the feedback is recorded, the automated checks must pass on the same revision before merge. [Run 4](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49091437744) verifies the Stage 1 setup at commit `e5913a2`. [Run 5](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49098001803) passed for [commit eb197d5](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/commit/eb197d5dd5957c9afd72f3262bf44ec8dc1ae63b), which added the fractional follow-up test. Container checks, review and release are still pending.

## What a reviewer can trace

- **Repository.** The commit identifies the notebook, extraction tool and workflow behind a check.
- **Build artifact.** Each stage contains the generated files for that stage. The final package adds the container configuration, smoke checks, quality settings and review record to the service, model and tests.
- **Prediction.** The response identifies the model version. The version and a saved request make it possible to compare two builds.
- **Release.** The planned staging check pulls the published image by its digest. The digest identifies the exact image that passed the check.

The synthetic examples can verify input handling and the priority boundary. Estimating the impact on real riders would require representative tickets and independent priority labels.
