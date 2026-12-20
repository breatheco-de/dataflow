# Engineering Overview

**Dataflow** — a GitOps-driven, queue-backed ETL engine that turns a git repository of unit-tested pandas scripts into scheduled batch and real-time streaming data pipelines, deployed on a single Heroku app instead of a cloud data platform.

This document showcases system design, patterns, and craft. Pair with [product.md](product.md) for product context.

> **Status: archived.** Built pre-AI. Designed and handwritten by Alejandro Sanchez ([alesanchezr](https://github.com/alesanchezr)): initial commit Sep 5, 2022, and "ready for production on version 0.1" on Sep 8, 2022, before ChatGPT's public launch on Nov 30, 2022. That covers the architecture: GitHub sync, the Celery task chain, the source/sink adapters, BigQuery loading and the pipeline authoring template. Charly Chacón (Charlytoc) maintained and extended it from 2023 to 2025. It ran in production at 4Geeks until July 2025 and is no longer maintained. This doc is the final architectural record.

---

## 1. Architectural thesis

Most teams that need "clean data from system A landing in warehouse B" get handed a reference architecture of five-plus managed services (ingestion, orchestration, compute, storage, warehouse). Dataflow compresses that stack into **one Django control plane + one Celery worker + Redis + Postgres**, and moves all pipeline logic out of the platform and into **git**.

The boldest choice: **pipelines are code, not configuration in a UI.** A pipeline project is a separate GitHub repo (scaffolded from `dataflow-project-template`) containing a `project.yml` manifest and one Python file per transformation, each exposing a pure `run(df, ...) -> df` function that is unit-tested locally before it ever reaches production. The engine pulls that repo through the GitHub API, materializes the manifest into relational models, and executes transformations as an ordered, asynchronous chain of tasks. Batch and streaming share **the same transformation code path**. The only difference is whether a `stream` payload is injected into the call.

In production the engine served **six pipeline projects defining 15 pipelines** across marketing leads, events and workshops, community support, product analytics and platform backups (see the [catalog](#5-production-pipeline-catalog)).

---

## 2. System at a glance

```text
 GitHub repo (project.yml + pipelines/<slug>/<step>.py)
        │  PyGithub pull (admin action)
        ▼
 ┌──────────────────────── Control plane (Django 3.2 / DRF, Daphne ASGI) ───────────────────────┐
 │  Django Admin = operator console: projects, datasources, pipelines, transformations, runs   │
 │  REST: POST /stream/<pipeline>  · POST /project/<id>/run  · GET /execution/<id>/buffer      │
 │  Scheduler: `manage.py run_pipeline` (external cron, 10-min tick)                            │
 │  SQL Explorer: /explorer/ (read-oriented ad-hoc SQL on the control-plane Postgres)          │
 └──────────────────────────────────────┬───────────────────────────────────────────────────────┘
                                        │ Celery tasks over Redis
                                        ▼
 ┌──────────────────────── Data plane (Celery worker) ─────────────────────────────────────────┐
 │ async_run_pipeline   → extract every source into CSV buffers (one per source position)     │
 │ async_run_transformation → pop next step, exec, write buffer, re-enqueue self (task chain) │
 │ async_backup_buffer  → snapshot buffer to Google Cloud Storage                             │
 └──────────────────────────────────────┬───────────────────────────────────────────────────────┘
                                        ▼
   DataSource adapters: BigQuery (read + write) · CSV in GCS (read + write) · Postgres/Heroku (read)
```

### Topology

| Package / app | Responsibility |
|---------------|----------------|
| `breathecode/dataflow/models.py` | Domain model: `Project`, `DataSource`, `Pipeline`, `Transformation`, `PipelineExecution` and the status enums |
| `breathecode/dataflow/actions.py` | GitHub sync: resolve repo/branch, fetch `project.yml` + transformation blobs, reconcile DB state with the manifest |
| `breathecode/dataflow/tasks.py` | Celery orchestration: extract → transform chain → load, retries, telemetry, failure containment |
| `breathecode/dataflow/utils.py` | Source adapters (`HerokuDB`, `RemoteCSV`) and `PipelineException` |
| `breathecode/services/google_cloud/` | BigQuery, Cloud Storage, credentials resolution adapters |
| `breathecode/dataflow/admin.py` | Operator console: pull from GitHub, run now, pause 1/30 days, abort run, backup buffer, sample/full data download |
| `breathecode/dataflow/management/commands/` | `run_pipeline` scheduler and `clean_execution_history` retention job |
| `breathecode/authenticate/` | Multi-token auth (login / temporal / one-time / permanent, with expiry) and per-user GitHub credentials |
| [dataflow-project-template](https://github.com/breatheco-de/dataflow-project-template) (separate repo) | Offline authoring kit: `validate.py`, `run.py`, `utils/core.py` |

**Tooling:** Python 3.10, Django 3.2, Django REST Framework, Celery 5 + Redis (broker, result backend, cache via `django-redis`), Postgres (`dj-database-url`), pandas / pyarrow, `google-cloud-bigquery` + `gcsfs`, PyGithub, Daphne (ASGI) + Channels, WhiteNoise, `django-sql-explorer` for ad-hoc SQL, Rollbar, pytest + pytest-django, pre-commit, MkDocs Material docs published by GitHub Actions to GitHub Pages, Heroku (`Procfile` with `release` / `web` / `celeryworker` process types), Docker Compose and Gitpod for local dev. The authoring kit uses pipenv scripts, DeepDiff and colorama.

---

## 3. Principles & patterns

1. **GitOps / pipeline-as-code.** `Project.github_url` + `branch_name` is the source of truth. `pull_project_from_github` fetches `project.yml` through the git tree API and **reconciles** the database with it: it creates missing pipelines, rewires `source_from` / `source_to`, upserts transformations with their `order`, and **deletes transformations that were removed from the manifest**. Every pipeline change is reviewable, versioned, and revertible through normal git workflow.

2. **Ports & adapters for data sources.** Every `DataSource` resolves through `get_source()` to an adapter behind a common interface: `get_dataframe_from_table()` for reads and `save_dataframe_to_table()` for writes. BigQuery and GCS-hosted CSV implement both; Postgres/Heroku implements reads only. Adding a backend means writing one class plus one branch in the factory.

3. **Transformations as pure functions over DataFrames.** The contract is `run(*dfs, stream=None) -> DataFrame`. The engine uses `inspect.getfullargspec` to bind exactly as many input buffers as the function declares, and it **fails fast** if a stream arrives at a transformation that doesn't accept a `stream` argument. Steps are small, composable, and testable without any infrastructure.

4. **Self-rescheduling task chain (continuation-passing over a queue).** Instead of running a whole pipeline in one long task, `async_run_transformation` pops one step, runs it, persists the intermediate buffer, and **re-enqueues itself** with the remaining steps. Each step is its own unit of work. This keeps runs abortable between steps (`ABORTED` status checked at every hop), gives each step its own status/stdout, and fits small worker dynos.

5. **Materialized intermediate state (buffers).** Every stage writes its output as a CSV buffer keyed by execution + pipeline + source position, and buffers are backed up to Google Cloud Storage. That gives you **inspectability** (download the exact data a step produced from the admin or `GET /execution/<id>/buffer`), **debuggability**, and a stable hand-off format between steps.

6. **Explicit status machine.** Pipelines, transformations, and executions move through `LOADING → OPERATIONAL | MINOR | CRITICAL` (plus `ABORTED` for runs). Status propagates upward: a failed transformation marks the execution and the pipeline `CRITICAL`. That gives you an at-a-glance health board in the admin.

7. **Pipeline graphs by composing datasources.** There is no DAG definition language. A pipeline's destination `DataSource` can be listed as another pipeline's source, so multi-stage graphs (fan-out, fan-in, multi-level) come from plain manifests. The **single-writer rule** enforced at sync time (one pipeline per destination) is what keeps these graphs safe: every intermediate table has exactly one producer.

---

## 4. Pipeline authoring kit

[dataflow-project-template](https://github.com/breatheco-de/dataflow-project-template) is an **offline SDK** for pipeline authors. You can build and test a whole pipeline project on a laptop or in Gitpod without the engine, Redis, Postgres or cloud credentials. Local CSV files in `./sources` stand in for production datasources. The kit follows the same rules as the engine, so code that passes locally behaves the same once it's synced. That's the shift-left testing story.

- **Same contract as the engine.** `utils/core.py` binds `run()` arguments with `inspect.getfullargspec` exactly like the worker does. It also checks the stream rules: `stream` must be the last argument, and it needs a default unless a stream is provided.
- **Fixture-based unit tests (`pipenv run validate`).** Every transformation file declares `expected_inputs` and `expected_output`, as lists of records or DataFrames. `validate.py` runs `run()` on the inputs and deep-compares the result with `DeepDiff(ignore_nan_inequality=True)`. It fails the step on any diff, on an empty output when rows were expected, and **when the output equals the input**, which catches no-op transformations. It also validates the manifest: each pipeline needs `sources` and exactly one `destination`.
- **End-to-end replay (`pipenv run pipeline --name=<slug>`).** `run.py` loads the manifest's sources from `./sources/*.csv`, runs the transformations in manifest order, and passes the first DataFrame along as the buffer, the same way the engine does. It writes a timestamped CSV to `./output`.
- **Stream simulation (`--stream=<file>.csv`).** Each CSV row becomes one `stream` payload, and the full transformation queue runs once per row. That reproduces the `POST /stream/<pipeline>` path locally.

The same layout (`project.yml`, `pipelines/<slug>/<step>.py`, `sources/`, `notebooks/`) appears in every production project. Exploratory Jupyter notebooks sit next to the tested transformation code.

---

## 5. Production pipeline catalog

Six pipeline projects ran on the engine: four in `breatheco-de` and two in `4GeeksAcademy`, linked from the template README.

| Project | Pipelines | Data flow | Technique shown |
|---------|-----------|-----------|-----------------|
| [dataflow-project-template](https://github.com/breatheco-de/dataflow-project-template) ("Lead Collection" sample) | 2 | Form entries + salutations CSV → CSV | Reference batch pipeline and stream pipeline |
| [4GeeksAcademy/dataflow-project-form_entry](https://github.com/4GeeksAcademy/dataflow-project-form_entry) ("Lead Collection") | 1 | `heroku-form-entry` (Postgres) → `bigquery-form-entry` | 10-step cleaning chain: datetimes, gclid ad-click attribution, full name, drop test rows, merge duplicates, normalize categories, lead type, phone country, location |
| [dataflow-project-events](https://github.com/breatheco-de/dataflow-project-events) ("Events Collection") | 4 | Heroku events + registrants → cleaned CSVs → `bigquery-event-and-checkins` → `bigquery-tags` | Fan-in merge, UTC timestamp normalization, first-time-registrant flag, exploding tags into rows with counts |
| [4GeeksAcademy/dataflow-project-public-support](https://github.com/4GeeksAcademy/dataflow-project-public-support) ("Public Support Collection") | 5 | Cohorts, users, Slack support channels, agents → `cleaned-support-channels` | 3-level graph: enrich users with cohort slugs, join Slack messages, split into questions and answers, merge back |
| [dataflow-attributed-events-pipeline](https://github.com/breatheco-de/dataflow-attributed-events-pipeline) (`attributed` branch) | 1 | `analytics_events_query` → `cleaned_attributed_analytics_events` | Identity stitching: backfills `user_id` / `email` from anonymous `user_pseudo_id`, dedupes, coerces numerics |
| [dataflow-4geeks-com-user-activity](https://github.com/breatheco-de/dataflow-4geeks-com-user-activity) ("BreatheCode Backup") | 2 | User assignments / subscriptions → `bc_user_assignments`, `bc_user_subscriptions` | Copies data unchanged as a backup (placeholder fixtures) |

The events project is the clearest example of a graph built purely from manifests:

```mermaid
flowchart LR
  herokuEvents[heroku-events] --> cleanEvents[clean_events]
  registrees[registrees_with_form_entries] --> cleanRegistrees[clean_registrees]
  cleanEvents --> cleanedEvents[cleaned-heroku-events]
  cleanRegistrees --> cleanedRegistries[cleaned-event-registries]
  cleanedEvents --> mergeDf[merge_dataframes]
  cleanedRegistries --> mergeDf
  mergeDf --> bqCheckins[bigquery-event-and-checkins]
  bqCheckins --> tagsPipe[new_tags_dataframe]
  tagsPipe --> bqTags[bigquery-tags]
```

---

## 6. The role of SQL

SQL handles **getting data in and landing it in the warehouse**. pandas handles the logic in between. The resulting shape is SQL extract, Python transform, then a warehouse bulk load.

### Extract pushdown

`DataSource.table_name` holds either a table name or a full `SELECT` statement. When it's a query, it runs **inside the source database**, so filtering, joins and column selection happen before any rows reach the worker.

- **Postgres / Heroku** ([`breathecode/dataflow/utils.py`](../breathecode/dataflow/utils.py)) uses `pandas.read_sql` over `psycopg2`. A bare table name becomes `SELECT * FROM <table>`. The connection string can be an environment variable name, resolved at runtime.
- **BigQuery** ([`breathecode/services/google_cloud/bigquery.py`](../breathecode/services/google_cloud/bigquery.py)) runs the query with `client.query(...).to_dataframe()` and appends `LIMIT 50000` when the query has no `LIMIT`. A bare table name reads the most recent 50,000 rows with `list_rows(start_index=...)`.
- The attributed-events source is named `analytics_events_query`, which suggests a query-backed datasource. That's an inference from the name: the query text lived in the production database, not in git.

### Where each engine sits

- **Postgres is source-only.** `HerokuDB` has no `save_dataframe_to_table`; it holds operational data (form entries, events, users).
- **BigQuery is both the warehouse and a source.** Writes don't use row-level `INSERT`s. The DataFrame is written as a CSV to GCS, then ingested with a **load job** (`load_table_from_uri`, schema autodetect, `CREATE_IF_NEEDED`, `allow_quoted_newlines`, optional drop-and-replace through `replace_destination_table`). Outputs such as `bigquery-event-and-checkins` then become SQL sources for downstream pipelines (`new_tags_dataframe`) and for reporting dashboards.

### Operator SQL console with a guardrail

`django-sql-explorer` is mounted at `/explorer/` ([`breathecode/urls.py`](../breathecode/urls.py)) for ad-hoc queries against the control-plane Postgres. `EXPLORER_SQL_BLACKLIST` is loaded from [`breathecode/sql_keywords.json`](../breathecode/sql_keywords.json). That file is generated by [`scripts/update_sql_keywords_json.py`](../scripts/update_sql_keywords_json.py), which scrapes the PostgreSQL keyword appendix and **blocks every keyword that isn't on a read-oriented whitelist** (`SELECT`, `JOIN`, `GROUP BY`, aggregates, date and string functions). The console is read-only by default, not just by convention.

### The control plane is relational

Projects, pipelines, transformations and executions are Django ORM models on Postgres. The scheduler's due check (`started_at <= now - frequency_delta_minutes`, built from `F()` and `Q()` expressions) runs **entirely inside the database** in [`run_pipeline.py`](../breathecode/dataflow/management/commands/run_pipeline.py). The `DurationAgr` / `RawSQL` helper in that file is unused leftover code.

### SQL trade-offs (honest record)

- Extract queries live in `DataSource` rows edited through the admin, not in git. They aren't reviewed or versioned like transformations, so the pipeline-as-code idea stops at the extract boundary.
- The two adapters detect queries differently. Postgres checks only the first 7 characters for `SELECT`, while BigQuery matches `SELECT` anywhere. A CTE (`WITH ... SELECT`) works on BigQuery but breaks on Postgres.
- Table names are put straight into the query text. That's acceptable only because datasources are created by trusted admins.
- The 50,000-row BigQuery read cap silently truncates larger extracts.

---

## 7. How product modes / domain goals are enforced

| Product behavior | Runtime mechanism |
|------------------|-------------------|
| **Batch** pipelines on a schedule | `run_pipeline` (cron every 10 min) enqueues pipelines whose `started_at` is older than `frequency_delta_minutes` (default 30 min), using an ORM `F()` expression so the scheduling check runs in SQL |
| **Streaming** single records | `POST /stream/<pipeline_slug>` creates a `PipelineExecution` with `incoming_stream` JSON; the same transformations run with `stream=` injected |
| One writer per destination | GitHub sync rejects a manifest if another pipeline already owns the target `DataSource` |
| Full refresh vs append | `Pipeline.replace_destination_table` drops and recreates the BigQuery table; otherwise the load job appends with `CREATE_IF_NEEDED` and schema autodetect |
| Operator control | Admin actions: run now, pause for 1 / 30 days (`paused_until` excluded by scheduler), remove pause, abort in-flight execution |
| Bounded warehouse reads | BigQuery reads cap at the most recent 50,000 rows (table reads use `start_index`; SQL reads get `LIMIT 50000` appended if missing) |
| Run-history retention | `clean_execution_history --pipeline=<slug> --days_old=<n>` |

**Load path into BigQuery:** the DataFrame is serialized to CSV in GCS, then ingested with a BigQuery **load job** (`load_table_from_uri`) rather than row-by-row streaming inserts. This is cheaper and atomic per run. `quoted_newlines` is configurable per datasource for messy text fields.

---

## 8. Reliability, security, operability

- **Retries with backoff:** all tasks inherit `BaseTaskWithRetry` (`autoretry_for=RetryException`, `max_retries=2`, `countdown=120s`, `retry_backoff=True`).
- **Failure containment:** a top-level guard in `async_run_transformation` catches anything unexpected and marks both the execution and the pipeline `CRITICAL` with `ended_at`. Runs never get stuck looking "in progress". `NotFound` from Google Cloud gets a dedicated, human-readable message naming the missing table.
- **Per-step observability:** each transformation's `print` output is captured by redirecting `sys.stdout` into an in-memory buffer and storing it on `Transformation.stdout` / `PipelineExecution.stdout`. Pipeline authors debug from the admin without shell access. Full tracebacks are appended through `log_exception`.
- **Resource telemetry:** tasks log elapsed wall time and memory delta (`psutil`) per hop.
- **Process isolation for pandas workloads:** the worker runs with `--concurrency 1 --max-tasks-per-child=1`, so every task gets a fresh process and memory from large DataFrames is released between steps.
- **Error tracking:** Rollbar is wired into Celery's `task_failure` signal and into the DRF exception handler.
- **Secrets boundary:** datasource connection strings can be an **environment variable name** instead of a DSN (resolved at runtime), and Google credentials are resolved through `services/google_cloud/credentials.py`. GitHub tokens are stored per user (`CredentialsGithub`), not globally.
- **Deploy:** Heroku `release` phase runs migrations. The web process is served by Daphne (ASGI), static files by WhiteNoise with compressed manifest storage. Redis TLS (`rediss://`) is handled for broker, backend, and cache.

**Known trade-offs (honest record):**
- Transformation code is executed with `exec()` inside the worker. That's acceptable for a trusted, internal, git-reviewed codebase, but it isn't a multi-tenant sandbox.
- Stream, run, and buffer endpoints are `AllowAny`, which assumes a private deployment.
- Buffers live on the worker's local disk (`./buffer`) with GCS as backup, so the design assumes the chain runs on one worker.
- The engine doesn't know about dependencies between pipelines. Each pipeline in a datasource-chained graph runs on its own schedule, so downstream tables catch up eventually rather than updating together.
- The user-activity manifest lists `process_user_subscriptions`, but the file is `process_subscriptions.py`. Syncing that project would fail with "Transformation file not found".
- Parts of `breathecode/services` and `breathecode/tests/mixins` came from the scaffold of 4Geeks' BreatheCode API and are not used by the dataflow domain. Automated tests cover those shared utilities more than the pipeline engine itself; pipeline correctness was tested in each project repo through the authoring kit.

SQL-specific trade-offs are listed in [section 6](#6-the-role-of-sql).

---

## 9. What this stack signals

- **Platform thinking under constraints:** delivered warehouse-grade ingestion (extract, transform, load into BigQuery, schedule, stream, observe) on commodity Heroku infrastructure instead of a multi-service cloud data stack.
- **GitOps and developer experience:** pipelines are reviewed, versioned, unit-tested Python with an offline SDK that follows the engine's rules. The platform reconciles itself to the repo, and the admin is the operator console.
- **Clean domain boundaries:** pluggable source/sink adapters, a pure-function transformation contract, SQL pushdown at the extract step, and one code path for both batch and streaming.
- **Queue-native orchestration:** a self-rescheduling Celery task chain with abort checkpoints, retries, and failure containment, plus multi-level pipeline graphs composed from datasources. That gives you DAG-runner behavior without running a DAG runner.
- **Proven on real, multi-team workloads:** six pipeline projects and 15 pipelines across marketing, events, support and analytics data, written by several contributors (alesanchezr, Charlytoc, charly-chacon, danielaaz04, kant). It ran in production processing thousands of records per day.

---

## Further reading

| Doc | Audience |
|-----|----------|
| [product.md](product.md) | PM product context |
| [../README.md](../README.md) | Setup, usage, debugging, maintenance commands |
| [../docs/](../docs/) | MkDocs developer docs (testing, mocks, fixtures) |
| [dataflow-project-template](https://github.com/breatheco-de/dataflow-project-template) | Authoring kit: how pipeline projects are written and unit-tested |
| [dataflow-project-form_entry](https://github.com/4GeeksAcademy/dataflow-project-form_entry) | Lead collection pipeline (Postgres → BigQuery) |
| [dataflow-project-events](https://github.com/breatheco-de/dataflow-project-events) | Events and workshops pipeline graph |
| [dataflow-project-public-support](https://github.com/4GeeksAcademy/dataflow-project-public-support) | Public support (Slack) multi-level pipeline graph |
| [dataflow-attributed-events-pipeline](https://github.com/breatheco-de/dataflow-attributed-events-pipeline) | Analytics identity-stitching pipeline (`attributed` branch) |
| [dataflow-4geeks-com-user-activity](https://github.com/breatheco-de/dataflow-4geeks-com-user-activity) | BreatheCode user activity backup pipelines |
