# AI operations

[![ci](https://github.com/iamkevinstreet/ai-operations/actions/workflows/ci.yml/badge.svg)](https://github.com/iamkevinstreet/ai-operations/actions/workflows/ci.yml)
[![codeql](https://github.com/iamkevinstreet/ai-operations/actions/workflows/codeql.yml/badge.svg)](https://github.com/iamkevinstreet/ai-operations/actions/workflows/codeql.yml)
[![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)

What every AI app costs, how often it is right, and where its time goes, from data anyone can
check. dlt loads what each app commits, dbt models it into marts with enforced contracts, and
Airflow 3 schedules the load and the build. The same models build in DuckDB on a laptop and in CI,
and in Databricks or Snowflake in production, on
[data-platform-aws-databricks](https://github.com/iamkevinstreet/data-platform-aws-databricks) or
[data-platform-aws-snowflake](https://github.com/iamkevinstreet/data-platform-aws-snowflake), which
provision where each runs.

The apps are [Grounded Q&A](https://github.com/iamkevinstreet/grounded-qa), the
[intake conflicts agent](https://github.com/iamkevinstreet/intake-conflicts-agent) and
[EEOC charge intake](https://github.com/iamkevinstreet/eeoc-charge-intake).

Case study: <https://kevindstreet.com/projects/ai-operations-warehouse/>

Interested in how this was developed or tested? Or just interested in talking? Email [info@kevindstreet.com](mailto:info@kevindstreet.com?subject=From%20GitHub%3A%20ai-operations). One or two sentences is enough to start.

This repository begins with a release snapshot of the project, made on Dec 6, 2026. The work
behind it is older, and [CHANGELOG.md](CHANGELOG.md) says where its history is kept.

## In the blueprint

Every project follows the same seven layers. This one reads the other projects' published data, so
it is the cross-project one, and it measures the AI rather than holding any.

| Layer | Here |
| --- | --- |
| Sources | Each app's committed run files and traces, and the workbench's price list, at pinned commits |
| Ingestion | dlt, merging on natural keys, under a Pydantic contract per raw table |
| Storage | `raw_ai_ops` in DuckDB, Databricks or Snowflake; a dated copy of the warehouse in the S3 lake |
| Modeling | Staging and intermediate views, then the `ai_ops` marts, with prices kept as type 2 history |
| Serving | The marts, and the dbt docs site with its lineage graph |
| Intelligence | None: it measures the apps' models |
| Product | Not yet: the dashboards and the site's figures will read the marts |

## Status

| | |
| --- | --- |
| Works today | The AI operations load and mart, end to end on DuckDB: dlt reads every app's committed run files and traces at pinned commits, and dbt builds 15 views, 15 tables, 4 unit tests and 92 data tests over them. The two DAGs run through Airflow 3.4 itself with `airflow dags test`. 28 offline tests, strict types and the code standard |
| Works on Databricks | The same load and build on the Databricks Free Edition's serverless 2X-Small SQL warehouse, from the daily workflow: all 128 models, seeds and tests pass, the reconciliation and the price check among them. On Nov 8 the load took 40 s with the warehouse warm (1 min 44 s from cold) and the build 68 s |
| Works on Snowflake | The same load and build on Snowflake's X-Small warehouses, from the daily workflow, each job signed in as a service user of its own with GitHub's OIDC token: all 128 models, seeds and tests pass, the reconciliation and the price check among them. On Nov 10 the load took 34 s and the build 32 s |
| Measured | On the apps' Nov 7 commits: 194 of 194 figures the apps published rebuilt from case rows, within rounding, and 319 of 319 model calls costed exactly at the workbench's list prices (below), on DuckDB and on Databricks alike |
| Works on AWS | The daily run on main copies the warehouse and its docs to the lake bucket, by date, through an IAM role it assumes with GitHub's OIDC token; first on Nov 9 |
| Written, not yet run | The Compose file's Airflow image, which needs Docker |
| Next | A semantic layer that defines the marts' measures once (the share judged right, the judge's agreement, cost per run); telling the LLM judge's calls apart from the answers' before cost per answer counts Grounded's judged runs; then the day the load stops at moved on, which lets in the four runs the apps have published since |

## Quick start

You need [uv](https://docs.astral.sh/uv/). Nothing else: no key, no account, no server.

```bash
make install   # the locked environment
make load      # every app's results at its pin, from GitHub, into data/generated/warehouse.duckdb
make build     # every seed, model, contract and test
make docs      # the dbt docs site with its lineage graph, in dbt/target/static_index.html
make test      # 28 tests, offline, on fixtures
```

To run the DAGs through Airflow, `make install-airflow` then `make dags-test`. To run Airflow's web
UI on this machine, set `POSTGRES_PASSWORD` in `config/.env` and `make up` (Docker).

## How it works

```mermaid
flowchart LR
    subgraph sources [Sources, read at pinned commits]
        G[Grounded Q&A results and traces]
        I[Intake agent results and traces]
        E[EEOC results and traces]
        P[Workbench price list]
    end
    subgraph load [dlt]
        L1[load ai-ops]
    end
    subgraph warehouse [DuckDB in dev and CI, Databricks or Snowflake in prod]
        R[(raw_ai_ops)]
        S[staging views]
        N[intermediate views]
        M[(ai_ops marts)]
    end
    G & I & E & P --> L1 --> R
    R --> S --> N --> M
```

1. **Load.** `python -m pipelines load ai-ops` lists each app's `data/evals/results/` at its pinned
   commit through GitHub's trees API, then reads each run file and trace from
   raw.githubusercontent.com. The pins in [`config/config.toml`](config/config.toml) are full commit
   SHAs, and a branch or short SHA is refused, so the same pins always give the same rows. Every table
   merges on its key, so a second load of the same pins changes nothing; a test proves it.
2. **Keep only numbers.** The apps' traces were recorded with prompt and answer text on, since their
   data is generated. The loader keeps each span's ids, times, status and GenAI attributes (model,
   tokens, cost, finish reason, tool name) and nothing a document or a person said: no prompt, answer,
   retrieval query, tool argument or value read. A test checks no raw column could hold text.
3. **Contract the raw tables.** Each raw table is a Pydantic model in
   [`pipelines/rows.py`](pipelines/rows.py), which dlt also reads for the table's columns. A field the
   contract does not know fails the load instead of adding a column.
4. **Model.** dbt staging views rename and cast; intermediate views line the two run formats up to one
   grain; the `ai_ops` marts are tables with enforced contracts. A trace's case id lives only on its
   root span, so a window function gives it to every span under it.
5. **Reconcile.** `fct_run_metrics` rebuilds every figure an app published in a run's summary
   (means, sums, ratios and nearest-rank percentiles) from the case rows, beside the published value.
   The build fails if any pair differs by more than the figure's rounding.
6. **Schedule.** One DAG loads, updating an Airflow asset; the build DAG is scheduled on the asset,
   not on a clock. Every task runs the same `python -m pipelines` command a person would.

## Results

From a load of the apps' Nov 7 commits, Nov 8, 2026, on DuckDB.

| | |
| --- | --- |
| Loaded | 16 run files (10 live, 2 offline, 4 retrieval), 600 cases and 60 scenarios, 7,800 scores, 893 spans, the 167 model calls and 224 tool calls the intake agent recorded, 11 model prices |
| Reconciled | 194 of 194 published summary figures, across 12 runs, rebuilt from case rows within rounding |
| Costed | 319 of 319 model calls: each recorded cost equals its tokens at the list price valid on its run's date |
| Spent | $7.02 on the 10 live runs |

Where extraction went wrong: EEOC's one run below 100% (Oct 17) missed in one field only. `issues`
was wrong on 28 of its 40 documents, and every other field was right on all 40, which is what the
EEOC project's own README says of that run. Every later run was right on every field.

Where a traced case's time goes, from the Nov 7 traces: the model call is 98.6% (intake agent) to
99.8% (EEOC, Grounded keyword) of it. Hybrid retrieval is 0.6% of a Grounded answer, the intake
agent's tool calls 1.1%, and every quote check under 0.1%. So the model is the lever for speed, and
the retrieval mode is a question of quality, not time.

| App, live run | Date | Cases | Judged right | Cost per case | Median | 95th percentile |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| EEOC, extraction | Oct 17 | 40 | 93.0% of fields | $0.0119 | 4.3 s | 4.8 s |
| EEOC, extraction | Oct 17 | 40 | 100% | $0.0134 | 4.2 s | 6.5 s |
| EEOC, extraction | Oct 26 | 200 | 100% | $0.0134 | 4.5 s | 5.6 s |
| EEOC, extraction | Nov 7 | 40 | 100% | $0.0133 | 4.4 s | 6.2 s |
| Grounded, keyword | Oct 29 | 56 | 86.7% of answers | $0.0079 | 2.7 s | 6.0 s |
| Grounded, hybrid | Oct 29 | 56 | 88.9% | $0.0084 | 2.7 s | 8.3 s |
| Grounded, keyword | Nov 7 | 56 | 88.9% | $0.0082 | 2.8 s | 5.8 s |
| Grounded, hybrid | Nov 7 | 56 | 88.9% | $0.0081 | 2.4 s | 6.3 s |
| Intake agent | Oct 29 | 20 | 100% of verdicts | $0.0246 | 7.9 s | 10.7 s |
| Intake agent | Nov 7 | 20 | 100% | $0.0245 | 6.7 s | 9.3 s |

Every model here is `claude-sonnet-5-5`. "Judged right" is each app's own measure, averaged over
its cases: `field_accuracy` (EEOC), `correct` (Grounded), and the verdict shown to the approver
matching the expected one (intake). The pins have since moved to each app's main of Dec 6, 2026,
and the load stops at Nov 8 (`[ai_ops] runs_before`), so it reads the same runs.

## The marts

| Model | One row per |
| --- | --- |
| `dim_apps`, `dim_models` | App, with the metric its runs are judged by; model, with its current list prices |
| `dim_model_prices` | Model per version of the price list, type 2: valid from its date until the next |
| `fct_eval_runs` | Evaluation run: cases, failures, cost, percentiles, tokens, the judged metric |
| `fct_eval_cases`, `fct_case_metrics` | Case of a run, with its tags and tokens; metric of a case |
| `fct_run_metrics` | Published summary figure, rebuilt beside the published value |
| `fct_model_calls`, `fct_tool_calls` | Model call, from the trace or the agent's record, list-priced; tool call |
| `fct_spans` | Span of a committed trace, with its case |
| `fct_retrieval_scores` | Measure of a question under one search mode in a retrieval run |
| `rpt_cost_by_month` | Month, app and model, over live runs |
| `rpt_run_changes` | Live run beside the last run of its name: how the judged metric, cost and time moved |
| `rpt_latency_by_operation` | Traced run and operation; an operation's time includes the spans under it |
| `rpt_field_accuracy` | Run and field, for an app that scores each field: how often the model read it right |

## Design

- **DuckDB in dev and CI, Databricks or Snowflake in production.** Every pull request builds and
  tests every model on real data in a minute, for nothing. The SQL keeps to what all three run
  (window functions, each written out in full, `percentile_disc`, dbt's cross-database macros),
  with the one sorted list written for each, and contract types are names all three accept. Databricks is a production
  target because the apps are AI products and one platform covers Spark, streaming, Delta tables
  readable as Iceberg, Unity Catalog and vector search; Snowflake is the other because many
  businesses already keep their warehouse there.
- **dlt for loading.** Each source is a short Python file a reviewer can read, with schema inference
  held in check by the Pydantic contract, merge loads on natural keys, and the same code for DuckDB,
  Databricks and Snowflake. The loading itself, dbt's runs and the command are the utils package
  `kds.pipelines`, which every project shares, so this repository holds only its own source.
- **Airflow only schedules.** Every task runs `uv run --no-sync python -m pipelines ...` in the
  locked environment, so a DAG holds no logic of its own, and moving to a hosted Airflow (Astro,
  MWAA) changes the deployment, not the code. The daily workflow runs the DAGs with
  `airflow dags test`, so there is no Airflow server to pay for.
- **Pins, not branches.** Results are read at full commit SHAs, so a load is repeatable and its
  rows can be traced to a commit and a git blob. The load also stops at a day, so a run an app
  publishes later waits until the marts can cost it and that day is moved on.
- **Keys, not passwords.** GitHub Actions reaches AWS through an IAM role that trusts this
  repository's main branch, by name and id, through GitHub's OIDC token, for an hour at most, and can
  list, read and add objects in one bucket, never delete them. The role and the bucket are
  provisioned in data-platform-aws-databricks, apart from the project, so the next project deploys
  onto the same platform without copying it. Snowflake likewise: the load and the build each sign in
  as a service user of their own, which trusts that one job of this repository, in an environment
  only main may use, through the same OIDC token; no Snowflake password or key exists.
- **No MinIO.** MinIO stopped publishing its community images in late 2025, so files to load stay in
  a folder locally; the loaders read S3 in CI and production.

## Configuration

Every setting is in [`config/config.toml`](config/config.toml), at its default, and a test keeps it
equal to the defaults in code: this project's own in [`pipelines/config.py`](pipelines/config.py),
and the warehouse, dbt, Databricks and Snowflake ones in `kds.pipelines`, which every project
shares. Secrets
go in `config/.env`; [`config/.env.example`](config/.env.example) names each. A load to DuckDB needs
none. See [`config/README.md`](config/README.md).

## Permitted hours

Development, builds, tests, licence scans, deployments and data refreshes run only outside weekdays
7:00 AM to 5:00 PM in Chicago (America/Chicago, daylight saving included). Every job in this
repository's workflows starts with the permitted-hours check from
[utils](https://github.com/iamkevinstreet/utils#permitted-hours), which refuses a job that could
still be running when those hours begin, with 15 minutes kept in reserve. The daily run is set for
06:23 UTC, which is 12:23 or 1:23 AM in Chicago, and each of its jobs has a timeout, so a late start
cannot carry it into those hours. Dependabot opens its weekly updates on Saturday at 6:00 AM, and
the workflow that lands them runs at 09:17 UTC on weekdays, 3:17 or 4:17 AM in Chicago.

How fresh the data is: the warehouse is refreshed once a day, at night in Chicago, and nothing here
is real time. A night's run loads, builds and tests everything on DuckDB first, and the Databricks
and Snowflake jobs start only when that passes, so data that fails a test replaces nothing on
either. The copy in the lake is written under the day's date after the tests pass, and earlier
days stay as they were. On each platform dbt rebuilds one table at a time, so a run that stops part
way can leave some tables a day newer than others until the next run finishes; no page or app
reads those tables. When each run last finished is on the
[daily workflow's page](https://github.com/iamkevinstreet/ai-operations/actions/workflows/daily.yml).
What it loads is each app's committed results at the commits in `config/config.toml`, so the
numbers change only when a pin or the day the load stops at moves.

What this does not control: GitHub may start a scheduled workflow late, which the check allows for;
Dependabot opens a security update when an advisory appears, at any hour; CodeQL's scan is a
security control and is left out; and nothing on GitHub stops a push.

## Testing

`make test` runs 28 tests with no network:

- the parsing of each format, on the apps' real Nov 7 results cut to a few cases (`tests/fixtures/`),
  each summary recomputed by the app's own summary code so the cut set still reconciles;
- the load end to end into a DuckDB file of the test's own, a second load changing nothing, no text
  column, and `dbt build` passing on what was loaded;
- the GitHub reader, the settings, the DAGs as Airflow parses them, and the Compose file and the
  Dockerfile's pinned bases.

`make check` runs ruff, strict mypy and the code standard. CI also loads the real results, builds on
them, validates the Compose file, and scans the whole history for secrets.

## Project layout

| Path | What it holds |
| --- | --- |
| `pipelines/` | The dlt source and its load, the raw contract, and the loads `python -m pipelines` runs; the command, the warehouse's settings and dbt's runs are the utils package `kds.pipelines` |
| `dbt/` | The dbt project: staging, intermediate and `ai_ops` models, seeds, macros and tests |
| `dags/` | The Airflow 3 DAGs ([`dags/README.md`](dags/README.md)) |
| `config/` | Every setting and the secrets template ([`config/README.md`](config/README.md)) |
| `tests/` | The tests and their fixtures |
| `data/` | Only `generated/`, ignored: the warehouse, dlt's state, Airflow's home ([`data/README.md`](data/README.md)) |
| `compose.yaml`, `Dockerfile` | Airflow and its Postgres on this machine |

Where it runs, the lake bucket, the role and the Unity Catalog setup, is
[data-platform-aws-databricks](https://github.com/iamkevinstreet/data-platform-aws-databricks); on
Snowflake, the database, warehouses, roles and service users are
[data-platform-aws-snowflake](https://github.com/iamkevinstreet/data-platform-aws-snowflake).

## Dependency licences

The `licences` job in CI installs every dependency group and lists the licence each dependency
declares, direct and transitive, from the installed packages. It fails on a licence outside the
allowed list that no person has reviewed. [`config/licences.toml`](config/licences.toml) records the
packages a person has decided to keep, and the ones found and not yet decided, which pass with a
warning.

On Dec 6, 2026 it listed 224 Python packages. 2 wait for review, each with what was found:
`text-unidecode`, `databricks-zerobus-ingest-sdk`.

It reads what packages declare, not licence texts; it does not list system libraries, GitHub Actions
or what a hosted runner brings; and a pass means nothing new needs a look, not that anything is
owned or cleared.

## Contributing

Changes come in as pull requests. Every commit in one must be signed off under the [Developer
Certificate of Origin](DCO), version 1.1: its message ends with a line `Signed-off-by: Your Name
<you@example.com>` that names the commit's author, which `git commit --signoff` adds. The `dco`
workflow checks each pull request from another person.

A sign-off is your own statement that you wrote the contribution, or otherwise have the right to
submit it, under this repository's licence, Apache-2.0. It does not transfer ownership: you keep the
copyright in what you wrote. Neither the line nor the check proves the statement true or the title
to the work clean. Commits made before this policy carry no sign-off, and none is added after the
fact.

A pull request's checks do not start on a weekday between 7:00 AM and 5:00 PM in Chicago; they run
when it is pushed to, or run again, outside those hours.

## Changelog and license

[CHANGELOG.md](CHANGELOG.md). Apache 2.0: see [LICENSE](LICENSE) and [NOTICE](NOTICE). Security
reports: [SECURITY.md](SECURITY.md).
