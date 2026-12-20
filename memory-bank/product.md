# Product Overview

**Dataflow** — clean and deploy datasets in batch or real time with plain Python, without assembling a cloud data platform.

Pair with [engineering.md](engineering.md) for how the system implements this.

> **Status: archived.** Used in production at 4Geeks from 2022 to 2025. No longer maintained or developed.

---

## What it is

A minimal, self-hosted pipeline engine. Teams write each data-cleaning step as a small, unit-tested Python function in a git repo, connect input and output sources (SQL databases, BigQuery, CSV files in Google Cloud Storage), and Dataflow runs those steps on a schedule or for each incoming record.

## Why it existed

Deploying a "serious" data pipeline in the cloud usually means stitching together many products and steps. Small and mid-sized organizations need the outcome (clean, up-to-date datasets in their warehouse) at a fraction of the cost and setup effort.

## Value proposition

- **Few steps, low cost:** one app with Postgres and Redis.
- **Pipelines live in git:** easy to collaborate on, version, and review.
- **Every step is unit-tested Python:** easier to maintain and to catch regressions.
- **Batch and streaming:** run whole datasets on a schedule, or clean single records as they arrive through a URL endpoint.
- **Debuggable by non-infra people:** each step's output and logs are visible in the admin.

## Users

- **Primary:** data-literate engineers and analysts at small and mid-sized organizations (first and main user: the 4Geeks internal team).
- **Operator:** whoever owns the deployment and manages sources, schedules, and pauses from the admin.

## Jobs to be done

- "Keep my warehouse table in sync with a cleaned version of my production data, without babysitting it."
- "When a new record arrives, clean it before it lands in the dataset."
- "When a pipeline breaks, show me which step failed and why."

## Beachhead

The 4Geeks internal data and marketing team, who move operational data out of the BreatheCode platform's Postgres database and CSV exports into BigQuery for reporting dashboards. Production use cases:

- **Lead generation dashboard:** clean incoming form entries (ad-click attribution, duplicates, lead type, phone country, location) to feed a dashboard of a dozen marketing metrics.
- **Events and workshops activity:** merge events with registrants and check-ins, and break attendance down by tag.
- **Public support monitoring:** turn Slack support channels into question and answer datasets to track support agents.
- **Analytics attribution:** link anonymous website visitors to known users in product analytics events.
- **Platform backups:** copy user assignments and subscriptions into the warehouse.

## Principles

- Small and boring beats powerful and complex.
- Code in git, not configuration hidden in a UI.
- Every step should be testable on a laptop.

## Scope

- **In:** batch pipelines, stream ingestion, BigQuery and CSV sources and destinations, Postgres sources, scheduling, pause/abort, run history.
- **Out (never built):** multi-tenant sandboxing, a visual pipeline editor, other warehouse connectors.

## Outcome

Six pipeline projects with 15 pipelines ran in production for 4Geeks, processing thousands of records per day, until the project was archived. See the [pipeline catalog](engineering.md#5-production-pipeline-catalog).
