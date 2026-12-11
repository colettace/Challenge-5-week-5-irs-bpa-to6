# Google Workstation implementation notes

## Workstation changes

| File or location | Change and verification |
| --- | --- |
| `scoring.py`, `test_scoring.py`, `contract.md` | Filled the two fallback branches, the five-test suite, and the request and response contract. The tests use stand-in responses and passed locally with `/home/user/practice/.venv/bin/python -m pytest -q -p no:cacheprovider test_scoring.py`. |
| `challenge.ipynb`, cells 1–5 and 12b | Set the learner schema, supplied the descriptions and rollback evidence, and used the versions returned by the registry for promotion and rollback. Cell 12b takes the feature and averages from the comparison table. The remote run used these cells with the course helpers. |
| `/home/user/practice/week-05/day-03/exercise-02-score-on-the-case-page/reference-app/scoring.py` | Ported the challenge's scoring function and defined its fallback in the app module. The app reads its endpoint settings from the process environment. Its 13 tests passed. The Flask test client rendered `no score now` with the endpoint environment variables unset. |
| `/home/user/practice/week-05/day-03/exercise-02-score-on-the-case-page/exercise.ipynb`, cell 3 | Filled in the prediction for a Workstation session without endpoint configuration. The exercise's `check.py` reported `Done` using its stand-in endpoint. |

## Databricks CLI substitutions

- Authenticated with the existing `course` CLI profile. The CLI found `course.learner_90` and a ready `trainer-case-selection` endpoint. The learner's registered model was absent before the run.
- Submitted a one-time Databricks serverless notebook run from Workstation, with run ID `167814418131878`. The job ran the Day 1 baseline training and registration from the course materials, used the challenge code to promote version 2 and restore version 1, and saved the rollback explanation on version 2. The runner restored the alias in a `finally` block if promotion succeeded.
- The same job ran the five scoring tests, obtained a live `yes` during warmup, made the course's 20-call burst, and computed the 500-request replay with the course helper. The workspace secret was read in the Databricks process. Downloaded `calls.json`, `comparison.csv`, `drift.json`, and `readback.json` from the job output. The training data stayed on Databricks.
- The burst ran from 17:31:05 to 17:31:06 UTC on 2026-12-11. All 17 unbroken calls returned scores. The three intentional failures returned HTTP 401, HTTP 400, and a timeout respectively. The leading drift feature was `other_income_amt`, which rose from 7,584.05 to 14,959.356.
- Filled `health.md` from `databricks serving-endpoints export-metrics trainer-case-selection -p course`. The 17:31 UTC export had no latency observations. The sample timestamped 17:32 UTC covered the minute ending immediately after the burst and reported 11 requests, one 4XX, zero 5XX, and 20 latency observations. Dividing the counts by 60 gave 0.183 requests/s and 0.0167 errors/s. Linear interpolation within the cumulative latency buckets gave P50 of about 10 ms and P99 of about 44.5 ms. The P99 bucket ends at 45 ms. The numbers describe the shared endpoint and use the export's buckets in place of reading chart points in the UI. [Databricks metric definitions](https://docs.databricks.com/aws/en/machine-learning/model-serving/metrics-export-serving-endpoint)

## Environment

- Ran `uv sync --locked` in `/home/user/practice`. It resolved 71 packages and checked 56. Workstation checks used that Python 3.12 environment with Requests, pytest, and Flask. The Databricks CLI used the local `course` profile.
- The Workstation app takes `ENDPOINT_URL` and `ENDPOINT_TOKEN` as process environment variables. The course's token lives in Databricks secret scope `course-week-05` under key `endpoint-token`. No value is needed in the source, notebook, or handoff.

## Final checks

- After the environment sync, reran all five challenge tests and all 13 practice-app tests. The practice exercise's stand-in check printed `Done`. A separate run of the Flask test client used the CLI to load the token into the process and verified a live `yes` for case `CS-2026-0002`. Running the route with the two endpoint variables unset returned `no score now`. These checks used the Flask test client on Workstation.
- Ran the same course checker as notebook cell 14 from the Workstation against the downloaded files. It printed six `Done` lines. Also checked the burst count and failure statuses, exact drift averages against `comparison.csv`, and the restored champion and candidate versions in `readback.json`.
