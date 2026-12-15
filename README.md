# Awlawiya | Support ticket priority

[**@mohammedqh1**](https://github.com/mohammedqh1) · [Notebook](notebooks/Awlawiya.ipynb) · [Architecture](ARCHITECTURE.md) · [Review PR #1](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/pull/1) · [Day 2 checks](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49242311593) · [Day 1 checks](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49098001803)

Awlawiya suggests a priority of `normal` or `high` for a synthetic support ticket. It considers how long the ticket has been open, how many times the customer has followed up and whether the service is interrupted. The API has no connection to a live support queue.

## Key results

| Evidence | Result |
| --- | --- |
| [API and model tests](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49499147917/job/152384848657#step:6:1) | 14 passed, including the exact cutoff and a new rounding case |
| [Code quality](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49499147917/job/152384848657#step:7:1) | Ruff passed, 9 files matched the formatter and mypy checked 5 source files |
| [Day 2 Docker Compose](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49242311593) | HTTP 200 for both priority labels and HTTP 422 for invalid input |
| [Day 3 review](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/pull/1) | Codex (AI) accepted the fix after retesting the cutoff. [Review](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/pull/1#pullrequestreview-6347268255) · [Response](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/pull/1#issuecomment-7728901160) · [PR checks](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/pull/1/checks) |

## Quick start

Use Python 3.12 in a fresh virtual environment. From the repository root, extract the marked cells from the [notebook](notebooks/Awlawiya.ipynb) into a new directory and start the API.

```sh
python tools/materialize.py notebooks/Awlawiya.ipynb build
cd build
python -m pip install -r requirements-dev.txt
python -m pytest -q
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Open [the local API documentation](http://127.0.0.1:8000/docs) to try a prediction. With the server running, use a second terminal from the repository root to run `python build/scripts/smoke.py`. For Docker Compose, the host port is 8081.

## Repository guide

| Location | Purpose |
| --- | --- |
| [notebooks/Awlawiya.ipynb](notebooks/Awlawiya.ipynb) | Source cells, engineering notes, tests and the review record |
| [tools/materialize.py](tools/materialize.py) | Extracts the files for the selected stage without running notebook code |
| [.github/workflows/workshop.yml](.github/workflows/workshop.yml) | Compiles, tests and packages the service, then publishes on a verified tag |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Request paths, ports and delivery steps |
| `build/` | Generated application, model, tests, Docker files and `REVIEW.md`. Recreate this directory from the notebook. |

## What changes when service stops?

Imagine two riders who opened support tickets two hours ago. Both followed up twice. One can still use the service. The other reports an interruption. Holding the other inputs constant makes it easy to see how the model uses that last piece of information.

| Service interrupted | Calculated score | Expected priority |
| --- | ---: | --- |
| No | 0.016288 | `normal` |
| Yes | 0.564396 | `high` |

These are calculated examples using the weights in `synthetic-lr-v1`. The priority changes at a score of 0.5. Neither score estimates how often a real support team would agree with the recommendation.

## API contract

| Request | Expected behavior |
| --- | --- |
| `GET /health` | Returns `200` while the API is running. |
| `GET /ready` | Returns `200` and the model version when loaded, or `503` if the model is unavailable. |
| `POST /v1/predict` | Returns a prediction with `200`, rejects invalid input with `422`, or returns `503` for a valid request when the model is unavailable. |

All three fields are required. `hours_open` accepts fractional hours from 0 to 720. `followups` accepts integers from 0 to 30. `service_interrupted` must be a JSON boolean. The API rejects additional fields.

## Day 3 · Regression and review

[PR #1](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/pull/1) tracks the proposed merge into `main`. These are branch runs for individual commits.

| Change | What the run showed |
| --- | --- |
| [Run 9 · Compile](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49498291455/job/152381914134#step:5:1) | Python source compiled before dependency installation and tests. |
| [Run 10 · Deliberate regression](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49498431310/job/152382393448#step:6:1) | A strict `>` returned `normal` at exactly 0.5. The boundary test failed and 12 tests passed. |
| [Run 12 · Repair](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49498649408/job/152383134923#step:6:1) | Restoring `>=` passed the original 13 tests. The review decision remained pending. |
| [Run 14 · Rounding test](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49499147917/job/152384848657#step:6:1) | All 14 tests passed after adding a check for scores just below 0.5. This run preceded the recorded AI review. |
| [Run 18 · Full verification](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49500074501) and [PR run 19](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49500086343) | Both checks passed for [5c355ca](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/commit/5c355ca74d71a476199ea39a939090b56c186648). All 14 tests, static checks, Compose requests and the port and title checks passed. The workflow saved `awlawiya-stage-3`. |

### Why the response keeps extra precision near 0.5

A ticket open for 70.12225 hours with no follow-ups and no interruption scored about 0.499999664. Returning the score rounded to six decimals displayed 0.5 alongside `normal`. The service now retains the raw score when rounding would cross the cutoff. The model and the priority rule are unchanged.

### Release status

The notebook records the [AI review](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/pull/1#pullrequestreview-6347268255) and [implementation response](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/pull/1#issuecomment-7728901160). The workshop uses the same assistant for both roles. The [Stage 3 checks](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/pull/1/checks) must pass before merge. A new version tag on the verified `main` commit triggers publication and temporary staging.

## Day 2 · Docker Compose verification

On 14 December 2026, [Actions run 7](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49242311593) built `awlawiya:workshop` from [commit 7bf30b4](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/commit/7bf30b41a4e4843261be80943b69dd65e1f8e5d6) and started the API. Once the model was ready, a second container sent HTTP requests to `http://api:8000`.

| Check | Observed result |
| --- | --- |
| [Colab notebook](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/blob/7bf30b41a4e4843261be80943b69dd65e1f8e5d6/notebooks/Awlawiya.ipynb) | 13 tests passed in 0.29 s |
| [Install and test](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49242311593/job/151491567883#step:5:1) | 13 tests passed in 0.46 s on GitHub Actions |
| [Run Compose acceptance](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49242311593/job/151491567883#step:7:1) | Both predictions used `synthetic-lr-v1`. The responses were `200 normal`, `200 high` and `422` for an empty JSON object (`{}`). |
| [Verify the Day 2 port and image label](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49242311593/job/151491567883#step:8:1) | Docker reported `127.0.0.1:8081` for container port `8000`. The title was `Awlawiya - Mohammed Alqahtani` and `.env.example` contained `API_PORT=8081`. |

The [request path diagram](ARCHITECTURE.md#docker-compose-request-paths) shows why the host and the smoke container use different ports.

### Reproduce the Compose checks

Download and extract [awlawiya-stage-2](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49242311593/artifacts/16730356209) from run 7. From the directory containing `compose.yaml`, run these commands with Docker Compose installed and `API_PORT` unset.

```sh
docker compose up --build --wait api
docker compose run --rm --no-deps smoke
docker compose port api 8000
docker image inspect --format '{{ index .Config.Labels "org.opencontainers.image.title" }}' awlawiya:workshop
docker compose down -v
```

## Day 1 · API tests

**Day 1 · Colab · 13 December 2026** — All **8 tests passed in 0.32 seconds** in the D1.C run. The test suite checks the priority threshold, the response fields and invalid inputs.

The additional test sends `0.5` as `followups` and expects HTTP `422`. A follow-up represents a single event, so only whole numbers count. A ticket can stay open for a fraction of an hour.

### Observed prediction

The Colab demo submitted this ticket to `POST /v1/predict` using FastAPI’s test client.

```json
{
  "hours_open": 2,
  "followups": 0,
  "service_interrupted": false
}
```

The API returned **HTTP 200** with the following body.

```json
{
  "priority": "normal",
  "score": 0.004084,
  "model_version": "synthetic-lr-v1"
}
```

### Validation and model readiness

| Check | Observed result | Interpretation |
| --- | --- | --- |
| Send `"0"` as the follow-up count | `POST /v1/predict` returned `422` | The API requires an integer, even when the text contains a digit. |
| Start the app with `model/unknown.json` | `GET /health` returned `200` | The API process stayed alive. |
| Check readiness with the same missing model | `GET /ready` returned `503` | The service correctly reported that it could not make predictions. |

The warning `Model did not load; prediction is unavailable.` came from the deliberate missing-file test.

### Valid request with a missing model

A separate local check on 14 December 2026 used the Day 1 files from commit `eb197d5`. With the same valid ticket as above and a missing model file, `POST /v1/predict` returned **HTTP 503** with `{"detail":"Model not ready"}`. This check ran separately from the eight Colab tests.

<details>
<summary>Reproduce the 503 response</summary>

Run this Python snippet from the extracted Day 1 artifact directory with the development dependencies installed. It changes the model path for one test client and leaves the model file intact.

```python
from pathlib import Path

from fastapi.testclient import TestClient

from app.main import create_app
from app.settings import Settings

ticket = {"hours_open": 2, "followups": 0, "service_interrupted": False}
with TestClient(create_app(Settings(Path("model/unknown.json")))) as client:
    response = client.post("/v1/predict", json=ticket)
    print(response.status_code, response.json())
    assert response.status_code == 503
    assert response.json() == {"detail": "Model not ready"}
```

</details>

### Verification record

| Check | Result | Evidence |
| --- | --- | --- |
| Colab setup | Ready | `Environment ready. Start with D1.A.` |
| GitHub Actions setup | Passed | [Commit e5913a2](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/commit/e5913a27872872c8e95fb59c4113c73a4e2fc8ac) · [Setup run 4](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49091437744) |
| Day 1 API tests in Colab | Passed | `8 passed in 0.32s` |
| Day 1 API tests on GitHub | Passed | [Commit eb197d5](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/commit/eb197d5dd5957c9afd72f3262bf44ec8dc1ae63b) · [Run 5](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49098001803) · [Verify workshop](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49098001803/job/151029362676) |

### How to reproduce Day 1

To repeat the checks in Colab, open an editable copy of the [Day 1 notebook](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/blob/eb197d5dd5957c9afd72f3262bf44ec8dc1ae63b/notebooks/Awlawiya.ipynb). Keep `STAGE = 1`, run the setup cells, then run the Day 1 sections in order through D1.C. The [workflow](.github/workflows/workshop.yml) rebuilds the project from the saved notebook and runs the Python tests on GitHub.

## Project origin

This project builds on the [Awlawiya workshop starter](https://github.com/almiyead-rgb/awlawiya-ai-software-workshop). The examples use synthetic data. Passing these checks demonstrates the behavior of the API on fixed examples. It does not establish prediction accuracy on real tickets.
