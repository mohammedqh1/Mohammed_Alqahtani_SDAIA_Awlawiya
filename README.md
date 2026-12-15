# Awlawiya | Support ticket priority API

**Mohammed Alqahtani** · SDAIA Academy · Software Engineering Practices for AI Systems

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/blob/main/notebooks/Awlawiya.ipynb)
[![Verification](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/workflows/workshop.yml/badge.svg?branch=main)](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/workflows/workshop.yml)

[Notebook](notebooks/Awlawiya.ipynb) · [Quick start](#quick-start) · [Architecture](ARCHITECTURE.md) · [Release evidence](SUBMISSION.md) · [v1.0.0](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/releases/tag/v1.0.0)

Awlawiya helps a support team decide which tickets to look at first. A FastAPI endpoint takes the time a ticket has been open, the number of follow-ups and whether service is interrupted. It returns a suggested priority, a score and the model version. All examples are synthetic and the service has no connection to a live queue.

![Two hours open and two follow-ups. Service available scores 0.016288, normal. An interruption raises the score to 0.564396, high.](assets/priority.svg)

The two tickets differ in one field. An interruption pushes this example over the **0.5** cutoff. A score exactly at the cutoff also receives `high` priority.

## Key results

| Check | Verified outcome |
| --- | --- |
| [Tests and quality](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49503815924/job/152401698718) | 14 tests passed. Ruff checked formatting and lint rules. mypy checked five source files. |
| [Docker Compose](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49503815924/job/152401698718#step:9:1) | The API listened on container port `8000` with host access through `127.0.0.1:8081`. OCI title `Awlawiya - Mohammed Alqahtani`. |
| [Published image](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49503815924/job/152401599458) | GHCR accepted `v1.0.0` from [verified commit 3d39656](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/commit/3d39656e823107e8b67c00972647b09b98602002). |
| [Temporary staging](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49503815924/job/152401905131) | A fresh pull by digest passed the HTTP checks for `normal`, `high` and invalid input. |

## Quick start

With Python 3.12, Git and Docker Compose installed, run the following from a terminal. The extraction step reads the marked notebook cells and writes 18 files to a fresh `build/` directory.

```sh
git clone https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya.git
cd Mohammed_Alqahtani_SDAIA_Awlawiya
python tools/materialize.py notebooks/Awlawiya.ipynb build
cd build
docker compose up --build --wait api
docker compose run --rm --no-deps smoke
```

You can also extract the [Stage 3 artifact](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49503815924/artifacts/16861467061) and run the two Docker commands from the folder containing `compose.yaml`.

Open [Swagger UI](http://127.0.0.1:8081/docs) or the [OpenAPI schema](http://127.0.0.1:8081/openapi.json). Try the following request while the API is running.

```sh
curl -sS http://127.0.0.1:8081/v1/predict \
  -H 'Content-Type: application/json' \
  -d '{"hours_open":2,"followups":0,"service_interrupted":false}'
```

The [Day 1 demo](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/blob/eb197d5dd5957c9afd72f3262bf44ec8dc1ae63b/notebooks/Awlawiya.ipynb) returned HTTP 200 for this ticket.

```json
{"priority":"normal","score":0.004084,"model_version":"synthetic-lr-v1"}
```

Stop the local services with `docker compose down -v` from the same directory.

<details>
<summary>Run the tests and API with Python only</summary>

From the generated `build/` directory in a fresh Python 3.12 virtual environment, run the following.

```sh
python -m pip install -r requirements-dev.txt
python -m pytest -q
python -m ruff check .
python -m ruff format --check .
python -m mypy app
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

In a second terminal in `build/`, run `python scripts/smoke.py`. Direct Python runs use port 8000. Compose publishes port 8081 by default.

</details>

## API contract

| Required JSON field | Accepted values |
| --- | --- |
| `hours_open` | Number from 0 to 720, including fractional hours |
| `followups` | Integer from 0 to 30. Both `"0"` and `0.5` fail validation. |
| `service_interrupted` | JSON boolean, either `true` or `false` |

Additional fields are rejected. The API checks inputs before it tries to score a request.

| Route | Model loaded | Model missing or corrupt |
| --- | --- | --- |
| `GET /health` | 200 alive | 200 alive |
| `GET /ready` | 200 ready with model version | 503 |
| `POST /v1/predict` with valid input | 200 with priority, score and model version | 503 |
| `POST /v1/predict` with invalid input | 422 | 422 |

## How the service works

FastAPI validates the request. The model adapter loads weights from `MODEL_PATH` at startup, and the domain code applies the cutoff to the raw score. Separating readiness from liveness lets Compose wait until predictions are available. See the [request and delivery diagrams](ARCHITECTURE.md).

**Why precision matters.** A ticket open for 70.12225 hours with zero follow-ups and no interruption scored about 0.499999664. Rounding to six decimals made the API display 0.5 alongside `normal`. The response now keeps the raw score when rounding would cross the cutoff. [PR #1](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/pull/1) documents the fix and the extra test. Codex assisted with implementation and review.

## Project structure

| Path | Contents |
| --- | --- |
| [notebooks/Awlawiya.ipynb](notebooks/Awlawiya.ipynb) | Source for all three stages, including tests, model, container settings and review notes |
| [tools/materialize.py](tools/materialize.py) | Extracts the current stage without executing notebook code |
| [.github/workflows/workshop.yml](.github/workflows/workshop.yml) | Checks branches and pull requests, then publishes and tests tagged builds |
| [SUBMISSION.md](SUBMISSION.md) | Daily results, [intentional failure](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49498431310), [repair](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49500074501), review, release SHA and exact image digest |
| `build/` | Generated locally. Includes `app/`, `model/`, `tests/`, `scripts/`, Docker files and `REVIEW.md`. |

## Model and limitations

The starter includes a logistic model, `synthetic-lr-v1`, fitted to 400 synthetic examples. The score is a ranking signal. It does not measure calibrated confidence. Before using the service for real tickets, I would compare predictions with independent support-team labels and measure how often urgent cases are missed.

Built from the Awlawiya workshop starter for the SDAIA Academy training program.
