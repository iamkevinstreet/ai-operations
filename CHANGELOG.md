# Changelog

Every release, newest first. Versions follow [Semantic Versioning](https://semver.org/).

## Release snapshot, Dec 6, 2026

This repository begins here. Its first commit is a release snapshot: the project as it stood on
Dec 6, 2026, with everything the entries below describe. The work was done between Nov 8, 2026 and
Dec 6, 2026 in a development repository, which is kept separately with every commit, branch, tag
and date. The dates in each file's header are from that history. A commit that an entry below
names belongs to that history and is not in this repository.

## Unreleased

- **The workbench format's rows take their case id by name.** `_kds` joined the shared parts and
  a case's id with `|` and spread the result into `CaseRow`, `ScoreRow` and `TagRow`. mypy 2.4.1
  typed the result's values `Any`; mypy 2.5.0 types them `Any | str` and refuses the three calls,
  so the update to 2.5.0 failed the checks. Each of those rows now takes its case id as a keyword
  of its own, beside the shared parts, as a retrieval row already did, so mypy checks the id as a
  string. The rows are the same: the six fixture runs parse to the same 277 rows as before, and
  the types pass on mypy 2.4.1 and on 2.5.0.
- **A way to write from here.** Under the link to the case study, the README gives the email address,
  with a subject that says the email came from this repository, so a reader who found the project on
  GitHub can write without going to the site first.
- **orjson is left out until it has a mended release.** Four advisories against orjson 3.13.0, the
  newest release, have no fix (PYSEC-2026-4403 to 4406), and no release dlt accepts is clear of
  them. Only dlt asks for orjson, and dlt runs on simplejson when it is not installed, so
  `pyproject.toml` excludes it and the lock no longer holds it. A build with it and a build without
  it have the same rows in every table and view but dlt's own state table, which changes on every
  run. The audit passes again. The exclusion comes out when a mended release is out.
- **The load stops at a day, and the pins move to Dec 6.** `[ai_ops] runs_before` leaves out a run
  stamped on that day or later, and is set to Nov 8, 2026. Each app's pin moves to its main of
  Dec 6, which holds the runs loaded before and four later ones (Grounded's two judged runs and
  its retrieval run of Nov 9, and the EEOC project's run of Nov 8), so the warehouse reads the
  same runs as it did and the four wait until the marts can cost a judged run. The price list is
  read at utils v0.8.5, where it is the same file as at v0.6.1. Only the commit each row was read
  at changes.
- **The toolkit, v0.8.0 to v0.8.5.** Every `kds-*` package moves to utils v0.8.5, and the three
  checks the workflows take from it (hours, licences, sign-offs) move with them, so the project
  pins one commit of the toolkit. Nothing in this project's code changes for it, and no other
  locked package moves.
- **The daily run publishes only what passed.** The Databricks and Snowflake jobs now wait for the
  DuckDB job, which loads, builds and tests everything first, so a night whose data fails a test
  replaces nothing on either platform. The README says how fresh the warehouse is, that nothing in
  it is real time, and what a run that stops part way leaves. Its opening no longer names who the
  project is for.
### Added

- **Permitted hours.** Every workflow job starts with the toolkit's hours check (utils v0.8.3) and
  has a timeout, so nothing starts when it could still be running on a weekday between 7:00 AM and
  5:00 PM in Chicago. Dependabot's weekly updates open on Saturday at 6:00 AM, Chicago time.
  CodeQL's scan and the sign-off check are left out, as a security control and a check that builds
  nothing.
- **Dependency licences.** A new CI job, `licences`, installs every dependency group and lists the
  licence each dependency declares, direct and transitive, failing on one outside the allowed list
  that no person has reviewed. `config/licences.toml` records what was reviewed and what waits, when
  anything is. 2 packages wait for review there.
- **Sign-offs.** A pull request from another person needs each commit signed off under the Developer
  Certificate of Origin, version 1.1, now in `DCO`. The `dco` workflow checks it, and the README
  says what a sign-off is and what it is not.

### Changed

- **filelock, 4.2.9 to 4.3.2,** past 17 advisories published against it since the last run of the
  audit, all mended by 4.3.0. Nothing else in the lockfile moves, and the audit passes again.
- **Two locked packages, past new advisories:** semver 3.1.0 to 3.1.3 (CVE-2026-140095) and
  Airflow's SMTP provider 3.2.0 to 3.2.2 (PYSEC-2026-4396). Nothing else in the lockfile moves,
  and the audit passes again.
- **Snowflake's connector, 4.8.1 to 5.2.0,** in the `snowflake` dependency group. The hold on it
  is lifted: version 5 is Snowflake's rewrite of the connector on a Rust core, dbt's Snowflake
  adapter has allowed it since 1.12.5, the version pinned here, and dlt sets no upper bound. The
  lockfile loses the twelve packages only the old connector needed, boto3, botocore and keyring
  among them. Checked without an account: on 5.2.0 both tools import, each signs in as before, as
  a workload identity with the job's OIDC token, to a local stand-in for Snowflake, and the
  offline tests pass. dbt's adapter passes three options the new connector does not know
  (`reuse_connections`, `insecure_mode` and `ocsp_root_certs_dict_lock_timeout`); the connector
  warns of each and sends it on as a session parameter. First run on Snowflake on 5.2.0: the
  scheduled `daily` run of Nov 14 loaded and built there, and all 128 models, seeds and tests
  passed, in the time the runs of the two days before took on 4.8.1: 40 seconds for the load job
  and 57 for the build, against 43 and 54 on Nov 13 and 43 and 46 on Nov 12. The new connector
  says more at warning level than the old one. In the load job's log it says that it could not
  read a cloud instance's metadata on the runner, and adds a line about proxy settings on each
  connection; in both jobs it says that the default of
  `enable_server_session_keep_alive_auto_detection` will change in a later version. None of it
  changes a result.

## v0.4.1 (Nov 10, 2026)

### Fixed

- **`rpt_run_changes` on Snowflake.** Its four `lag()` calls shared a named window
  (`window w as (...)`), which DuckDB and Databricks accept and Snowflake does not, so the first
  Snowflake build stopped at its unit test: 124 of 128 passed, and the model and its two tests were
  skipped. Each window is now written out in full, which all three run.

## v0.4.0 (Nov 10, 2026)

Snowflake, as a second production warehouse beside Databricks. Not yet run there: it waits on
data-platform-aws-snowflake being applied.

### Added

- **The load and the build on Snowflake.** Once the repository's `SNOWFLAKE_DATABASE` variable is
  set, the `daily` workflow loads every app's results into Snowflake and then builds and tests every
  model there. Each job signs in as a service user of its own, with the OIDC token GitHub gives the
  job in its environment, `snowflake-load` or `snowflake-build`, so no password or key exists for
  either; the account is a secret, masked in the logs in either case.
- A `snowflake` dbt target, a Snowflake form of the sorted list macro, a `snowflake` dependency
  group (`dbt-snowflake` 1.12.5 and `dlt[snowflake]`, with Snowflake's connector held at 4.8.1, the
  last release before its rewrite), and `[snowflake] database` in the settings.

### Changed

- The utils packages move to v0.8.0 (`70d6dd8`), which adds the Snowflake destination. The price
  list is still read at `9715718`.

## v0.3.0 (Nov 9, 2026)

The settings, loads, dbt runs and command that every project's data layers need are now the utils
package `kds-pipelines`, which this project's code was the first copy of.

### Added

- **Dependency updates land by themselves.** Dependabot groups each week's updates into one pull
  request per kind (Actions, Python), and the `dependency-updates` workflow lands them every
  weekday: it applies the oldest open one to `main` as an ordinary commit, refreshes the dates in the
  headers it changes, runs the whole of CI on that commit, and moves `main` to it only when every
  check passes. One whose checks fail is labelled "needs a person" and waits; one that changes a
  workflow waits for the `DEPENDENCY_UPDATES_TOKEN` secret.

### Changed

- `python -m pipelines` is `kds.pipelines`' shared command, and the settings build on its
  `PipelineSettings`: the warehouse, dlt's state, dbt and Databricks settings, with Databricks
  refused when half set up. This project keeps only its own: GitHub's, and the AI operations load's
  pins, schema and price list.
- The load of the apps' results is `load_ai_ops` in `pipelines/ai_ops.py`, beside its source;
  `pipelines/__main__.py` only names it.
- The utils packages move to v0.7.0 (`df52461`). The price list is still read at `9715718`.

### Removed

- `pipelines/warehouse.py` and `pipelines/transform.py`, now in `kds.pipelines`.

### Tests

- The real load and build on DuckDB, from an empty warehouse: the same 26 raw and mart tables with
  the same row counts as before, all 128 models, seeds and tests passing, and 194 of 194 published
  figures reconciled. 27 offline tests.

## v0.2.0 (Nov 9, 2026)

Renamed from data-platform: this repository is now the AI operations project, one use case among
the projects, and the platform it runs on is a repository of its own.

### Changed

- The project is `ai-operations`, the dbt project and profile `ai_operations`, and the local
  Airflow's folder `/opt/ai-operations`, read from `AI_OPERATIONS_HOME`.
- The daily copy to the lake writes under `ai-operations/`, so each project deploying onto the
  platform keeps to its own prefix.

### Moved

- The Terraform for AWS and Databricks and the bootstrap, with their tests, to
  [data-platform-aws-databricks](https://github.com/iamkevinstreet/data-platform-aws-databricks),
  whose CI role trusts this repository by name and id. The Compose and Dockerfile tests stay here,
  in `tests/test_compose.py`.
- The EEOC's national charge receipts loader, its DAG and its tests, out of this project: they
  belong to the EEOC charge warehouse, in eeoc-charge-intake, and are restored there from this
  repository's history at 8c6b715.

### Tests

- 27 offline tests; openpyxl and python-hcl2 are no longer dependencies.

## v0.1.0 (Nov 8, 2026)

The first release: the AI operations load and mart, the schedules and the infrastructure.

### Added

- `python -m pipelines load ai-ops`: a dlt source that reads every app's committed run files and
  traces at pinned commits, and the workbench's price list, into `raw_ai_ops`, merging on each
  table's key. Pins are full commit SHAs only. Spans keep their ids, times, status and GenAI
  numbers, never prompt, answer or tool text.
- The raw contract: one Pydantic model per raw table, which dlt reads for the columns, and models of
  the apps' file formats, so a changed format fails the load.
- `python -m pipelines load eeoc-stats`: the EEOC's charge receipts by basis, read from the XLSX by
  its shape. It first read the EEOC's real file in CI on Nov 8, 338 rows over FY1997 to FY2025;
  until its figures are checked against the EEOC's published totals, CI reports a failure there
  without failing the build.
- The dbt project: 11 staging views, 4 intermediate views and 15 `ai_ops` marts with enforced
  contracts, 2 seeds, 4 unit tests, 92 data tests, and source freshness. `fct_run_metrics` rebuilds
  every published summary figure from case rows, and the build fails on any that differs beyond
  rounding; a singular test holds every recorded call cost to the list price.
- Three Airflow 3 DAGs: two loads that update assets, and a build scheduled on either asset.
- Terraform for AWS (a private, versioned, TLS-only bucket and a CI role assumed through GitHub's
  OIDC token) and for Databricks (catalog, schemas, a landing volume, groups and grants).
- `compose.yaml` and a Dockerfile for Airflow and its Postgres on one machine.
- `infra/bootstrap.sh`: the AWS side built once from CloudShell, with Terraform's state in a private,
  versioned bucket of its own.
- On Databricks, the catalog comes from the `DATABRICKS_CATALOG` variable, and a pasted
  `https://` host is accepted; tags are sorted the way each adapter can sort them.
- CI: lint, strict types, the code standard, 34 offline tests, the audit, the DAG tests, the real
  loads and build, Terraform's format and validation, and the Compose file's. A daily workflow runs
  the DAGs with `airflow dags test`, copies the warehouse to S3 once `AWS_REGION` is set, and runs
  the loads and models on Databricks once `DATABRICKS_CATALOG` is set.
- Whatever names an account (the AWS role and bucket, the Databricks host, HTTP path and token) is
  a repository secret, so the public workflow logs mask it, the AWS account id included.
- The CI role trusts GitHub's OIDC subject in the form every repository made after July 15, 2026
  carries, owner and repository by name and by id. The first sign-in from main, Nov 9, was refused
  under the old, name-only subject; a refused sign-in now prints the claims it offered.
- First runs on Databricks, Nov 8: the load and all 128 models, seeds and tests pass on the Free
  Edition's 2X-Small SQL warehouse. The first build broke one contract: `percentile_disc` returns a
  double there, so the run percentiles are cast to bigint, which loses nothing.
