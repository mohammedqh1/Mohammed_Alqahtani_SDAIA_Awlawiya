# Awlawiya · Release evidence

**Mohammed Alqahtani** · [@mohammedqh1](https://github.com/mohammedqh1) · 15 December 2026

[Repository](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya) · [Project overview](README.md) · [Architecture](ARCHITECTURE.md) · [Released notebook](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/blob/3d39656e823107e8b67c00972647b09b98602002/notebooks/Awlawiya.ipynb)

## Source and review

[Release v1.0.0](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/releases/tag/v1.0.0) uses the [verified main commit](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/commit/3d39656e823107e8b67c00972647b09b98602002) `3d39656e823107e8b67c00972647b09b98602002`. Subsequent documentation and repository cleanup are separate from this release.

| Evidence | Observed result |
| --- | --- |
| [Day 1](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49098001803) | 8 tests passed in Colab. Fractional follow-ups returned 422. A missing model left the process alive but unavailable for prediction. |
| [Day 2](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49242311593) | 13 tests passed. Compose verified both predictions, invalid input, the published port and the image title. |
| [Intentional regression](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49498431310) | Changing `>=` to `>` classified 0.5 as normal. The boundary test failed and 12 tests passed. |
| [Repair](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49498649408) | Restoring `>=` passed all 13 tests. Review was still pending. |
| [Merged PR #1](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/pull/1) | [AI review](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/pull/1#pullrequestreview-6347268255) and [response](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/pull/1#issuecomment-7728901160) document a separate rounding bug. Codex assisted with both implementation and review. |
| [Repaired green run](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49500074501) | All 14 tests passed, including the added precision test. Ruff and mypy passed. |
| [Verified main](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49500537897) | The merged commit passed Stage 3 before tagging. |

## Container and staging

[Run 23](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49503815924) used the commit above. [Download awlawiya-stage-3](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49503815924/artifacts/16861467061) for the 18 generated files. GitHub may require sign-in. The [quick start](README.md#quick-start) also rebuilds them from source.

| Check | Result |
| --- | --- |
| [Compose HTTP](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49503815924/job/152401698718#step:8:1) | Both normal and high returned 200 with model `synthetic-lr-v1`. An empty object returned 422. |
| [Port and title](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49503815924/job/152401698718#step:9:1) | `127.0.0.1:8081` maps to `api:8000`. The OCI title is `Awlawiya - Mohammed Alqahtani`. The example sets `API_PORT=8081`. |
| [GHCR publication](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49503815924/job/152401599458) | The registry denied the first push. The retry succeeded with the same tag and source commit. |
| [Temporary staging](https://github.com/mohammedqh1/Mohammed_Alqahtani_SDAIA_Awlawiya/actions/runs/49503815924/job/152401905131) | A fresh runner pulled the digest below. Normal and high returned 200 and invalid input returned 422. |

```text
ghcr.io/mohammedqh1/mohammed_alqahtani_sdaia_awlawiya@sha256:89633f5dc141898a3f3cd8d79247fdaffb4c5b1421d705694a3c3bd40831902a
```

**Engineering decision** · I separated liveness from readiness so callers can tell when the API is running but the model cannot serve predictions.

**Production limitation** · The tests use synthetic examples, so real-world error rates still require independent evaluation on representative tickets.
