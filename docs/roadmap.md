# Roadmap

## Decisions (2026-11-17)

| Topic | Decision |
|---|---|
| Scope | Any language and any team. Python services are supported first. |
| Purpose | Check logs **and** help services comply: ship a logging-setup library as well as the checker. |
| Distribution | Public PyPI package `logwarden` is the main channel. A git tag is the single version for every channel. |
| Standard | `docs/standard.md` here is canonical. Project ADRs (e.g. ai-suite ADR-0001) link to it and only add project-specific notes. |
| Agents | Claude Code plugin from this repo's own marketplace, with versioned updates. Other agents get the `AGENTS.md` snippet. |

## Distribution

```
                git tag vX.Y.Z
                      │
  ┌───────────────────┼────────────────────┬──────────────────────┐
  ▼                   ▼                    ▼                      ▼
PyPI: logwarden    GitHub Action        Docker image          Claude Code plugin
CLI, pytest        uvx logwarden        weaver + logwarden    skill, MCP (uvx),
plugin, MCP,       ==X.Y.Z check        for non-Python CI     /logwarden:check
rules, docs,
logging lib
```

Package layout (extras keep the base install small):

| Install | Gives |
|---|---|
| `logwarden` | CLI, pytest plugin, rules, registry, docs. Weaver downloads on first run |
| `logwarden[mcp]` | `logwarden mcp` server |
| `logwarden[structlog]` | `logwarden.logging.configure()` and the test helpers |

## How a project connects

```toml
# pyproject.toml, or logwarden.toml in projects without Python
[tool.logwarden]
fields = "logwarden-fields.yaml"
upstreams = ["api.openai.com"]  # hosts whose failure path must be tested
baseline = ".logwarden-baseline.json"
disable = { adr_non_json_line = "reason" }   # each disabled rule needs a reason
```

1. `uv add --dev logwarden`, or `uvx logwarden` with no install
2. `logwarden init` writes the config and fields file
3. CI: `uses: Ingeniator/logwarden@vX.Y.Z`
4. Agents: `/plugin marketplace add Ingeniator/logwarden`, then `/plugin install logwarden`

## Milestones

Each milestone's release notes are written in `docs/releases/` before work starts, and
verified claim by claim before the tag (see "Releasing" in `AGENTS.md`).

### M1 (v0.3.0): one package, every channel
- Port the CLI from bash + jq to Python, with the same commands, `--json` fields and exit codes.
  Rules stay in Rego and run in Weaver.
- Ship the rules, registry, docs and templates as package data. Read `[tool.logwarden]` / `logwarden.toml`.
- pytest plugin and MCP server (`logwarden mcp`) move into the package.
- The GitHub Action runs `uvx logwarden==X.Y.Z`. PyPI release uses trusted publishing from a tag.
- Claude Code plugin + `marketplace.json`, with the skill, MCP config and `/logwarden:check`.
- ai-suite ADR-0001 points to `docs/standard.md`.

### M2 (v0.4.0): safe to adopt on existing services
- Baseline: `logwarden baseline` records the current findings, and `check` fails only on new ones.
- Sensitive-data rule (§8): sensitive key names plus value patterns (JWT, API-key prefixes,
  emails, card numbers).
- Non-JSON line rule (§1), and a trace-id/span-id format rule.
- `disable` in config, with a reason required.

### M3 (v0.5.0): make good logs the easy path
- `logwarden.logging.configure(service_name=..., ...)`, the reference structlog setup
  (required fields, trace context, exceptions → semconv, redaction, noise control).
- Test helpers: `assert_failure_logged`, `extract_error_code`, `extract_error_message`, `scrub`.
- Upstream failure coverage: every host in `upstreams` has a failure log in the run.

### M4 (v0.6.0): any language (done)
- Docker image for CI without Python: `ghcr.io/ingeniator/logwarden`.
- Capture over OTLP for any language with an OTel SDK: `logwarden capture`, logwarden's own
  OTLP/HTTP receiver (Weaver's receiver returns no lines, so baseline and upstream coverage
  wouldn't work with it).
- Setup recipes for Node (pino), Go (slog) and Java (logback), with example output that passes.
- Source checks: Semgrep rules and `logwarden lint-code`. (The Ruff and sloglint config has
  been recommended in `docs/integration.md` §6 since 2026-11-18.)

### M5 (v0.7.0): review what a change does to the logs (done)
- Snapshots and `check --compare` against the base branch: new and fixed findings, new event names.
- Self-contained HTML report (`--html`) and Markdown summary (`--markdown`).
- GitHub Action: base snapshot through the Actions cache, one PR comment updated on each push, report artifact.
- Event catalog: `logwarden catalog`, a committed `logwarden-events.toml`, and the rule
  `adr_event_catalog` when it is configured.

### M6 (v0.8.0): findings on the source line; analyse Kibana exports (done)
- SARIF from `check` (callsite fields from `configure(callsite=True)`) and `lint-code`; the
  Action uploads it to code scanning.
- `check` reads Kibana CSV reports, Elasticsearch `_search` responses and NDJSON dumps.
- `[source]` unwraps records that Fluent Bit wrapped (`log` string, `Merge_Log`, metadata).
- Per-service metrics: a breakdown in every output, and `--metrics` in Prometheus text format.
- pre-commit hook for `lint-code`.

### M7 (v0.9.0): a first useful result in 10 minutes, without code changes (done)
- Rule profiles: `essential` (sensitive data, non-JSON lines, required fields) to start with,
  `standard` (every rule) as the default.
- Ranked fixes: findings grouped by source line or logger and event, "Fix first" in every report.
- Scheduled check of the logs already in Elasticsearch (GitLab template job or cron), compared
  with the previous run, metrics to a Pushgateway, a Grafana dashboard.
- Four "Start here" pages (Elasticsearch, GitLab, GitHub, AI agents); everything else under
  "Advanced". `STABILITY.md`: the public interface, how it changes, the conditions for 1.0.
- Decided 2026-11-22: no long-running `watch` service. The team using logwarden runs it in CI
  only, with no shared state, and an hourly job gives the same view with nothing to operate.

### M8 (v0.10.0): from `essential` to the full standard in one reviewed change (done)
- `init --from LOGS` writes the fields file from real logs, declaring custom fields but not
  synonyms or sensitive-looking fields; the summary shows how big the move to `standard` is.
- Weekly workflow that opens a PR for new Weaver and semconv pins.

### M9 (v0.11.0): which log calls do the tests run?
- Outcome: `logwarden log-coverage` shows, per file and level, the log calls that no test runs
  (from coverage.py data) or that never wrote a line (from captured logs), with an opt-in CI
  gate such as "every error path is tested". Python first.

### M10 (v0.12.0): does checking metrics pay off?
- Outcome: a go/no-go decision. An experimental `check --signal metrics` on saved Prometheus
  text: Weaver's findings with hints, the label rules shared with logs, and cardinality
  (unbounded labels, series budget), one finding per metric and label.
- Trial on the `/metrics` output of five real services, compared with `promtool` and Weaver
  alone, with a written decision rule (see the [v0.12.0 notes](releases/v0.12.0.md)).
- **Decision (2026-11-24): go.** In 4 of 5 services logwarden found problems worth fixing that
  neither `promtool` nor Weaver alone reports usefully; 1 of 109 findings was not worth fixing.

### M11 (v0.13.0): metrics used properly
- Outcome: a service's metrics are declared, complete for its kind, and safely alerted on: the
  renames logwarden suggests can't silently break an alert.
- `init --from --signal metrics`; no `deprecated` on a domain metric's own label;
  `adr_metric_name`; required metrics per kind of service (`[metrics] kind`) and per service;
  per-metric series budgets; alert and recording rules checked against the metrics (unknown
  metric or label, misuse, coverage), with a trial on six services' rule files. Still
  experimental.

### M12 (v0.14.0): metrics in the everyday workflow
- Outcome: metrics checked with one option in the same CI, merge request and reports as logs,
  and `--signal metrics` stable.
- Baseline and compare for metrics; OTLP input and `capture /v1/metrics`; resource and entity
  checks; SARIF, Code Quality, HTML for metrics; a standard Grafana dashboard per `kind`
  preset; the GitLab template, the Action and MCP.

### 1.0
- When at least two teams have used logwarden for a month with no change to the public
  interface needed (see `STABILITY.md` from v0.9.0).

### Later
- `logwarden watch`: a long-running check of the live stream (Kafka, Fluent Bit http,
  OTLP), if a user needs findings within minutes rather than an hour.
- `lint-code` rules for metric names and labels in instrument-creation calls.
- Consistency across signals: the same attribute names in a service's logs and metrics.

## Under discussion (2026-12-03)

Not part of the plan: the milestones above and the current focus don't change until this is
decided.

**The question.** The goal behind logwarden is easier operation and support of services
through one standard for logs, metrics and alerts. Success means a support team can take over a
service with little onboarding, and has clear instructions and response plans for incidents.
Today logwarden is a checker for logs and metrics. Is that enough for the goal?

**What we found.** In the services we looked at, 76 alerts all have `summary`, `description`
and `severity`, but none has a `runbook_url`, and there are no runbooks or response plans.
Dashboards exist per service as separate copies. Five services carry near-identical sets of
13–14 alerts and about 20 SLO recording rules, copied by hand. Alertmanager receivers are
placeholders. An on-call engineer gets an alert with a description and no answer to "what do I
do now".

**The critique.**
- Most releases went into depth and channels (languages, Kibana exports, review comments,
  SARIF, Code Quality, log coverage, MCP). That helps adoption, but for onboarding a support
  team one runbook per alert is worth more than log coverage or SARIF.
- Every release is verified by "the rule catches X", and 1.0 is defined by interface
  stability. Nothing measures onboarding or incident response.
- The registry, the event catalog and the metric presets describe how a service reports
  failure, in a form a machine can read. Today they are used only to check, not to give the
  on-call engineer anything.

**Candidate additions**, by expected effect on the goal:
1. **A runbook for every alert.** Check that each alert has a `runbook_url` to a file with the
   required sections (what it means, user impact, first checks, actions, escalation). Generate
   a skeleton from the alert, the `kind` preset and the event catalog: the service's failure
   events, a log query by `event` and `trace_id`, the dashboard panel.
2. **A service passport:** owner, `kind`, dependencies, SLOs, where the logs, dashboard, alerts
   and runbooks are, how to restart. Use Backstage's `catalog-info.yaml` if Backstage is in use.
3. **A standard alert and SLO set per `kind`**, generated rather than copied, with drift
   reported. SLO rules through [Sloth](https://sloth.dev/) or OpenSLO specs, not our own.
4. **A standard dashboard per `kind`**: moved into the plan as part of
   [v0.14.0](releases/v0.14.0.md) (2026-12-03). Still under discussion: checking a service's
   own dashboards for metrics that don't exist (they break on a rename like alerts), and the
   on-call path alert → panel → logs by `trace_id` → trace, which needs exemplars in the
   metrics standard.
5. **Severity and routing policy:** what pages and what becomes a ticket, an `owner`/`team`
   label on every alert, Alertmanager routes checked against the passport.
6. **Process outside the tool:** incident levels, escalation, communication, postmortem
   template, on-call onboarding guide. These belong in the project's ADRs or handbook;
   logwarden can at most check the links to them.

**What it would change.** The core idea stays: one standard, checked in CI, no manual
review. The scope of the standard changes, from telemetry names to whether a service can be
operated (telemetry, alerts, runbooks, passport). The mode changes from check only to check plus
skeletons, like `init --from`. The user becomes the support team as well as the service's
developers. The "Purpose" decision above would no longer hold and would need a new one.

**Boundary, if we go.** logwarden checks the operability contract and generates skeletons and
specs for other tools (Sloth/OpenSLO, Grafana, Backstage). It doesn't render dashboards, run a
catalog or define the incident process. Presets and runbook sections stay generic; anything
specific to one organisation goes in its ADRs. Why logwarden rather than a separate tool: the
value is the link between a log event, a metric, an alert and a runbook, and the registry and
event catalog that make that link already live here.

**Risks.** Loss of focus: each area brings a new input format (rule files, dashboard JSON,
runbook Markdown). The name "logwarden" would stop describing the product; renaming breaks
PyPI, the Action and the plugin, so it would wait until 1.0.

**Possible plan changes, if we go.**
- v0.13.0 also requires `runbook_url` and checks dashboards against the metrics.
- A new milestone right after v0.13.0, before v0.14.0: the service's operations pack
  (passport, alert/SLO and dashboard set per `kind`, runbook skeletons, drift check).
- 1.0 defined by the goal: every alert has a runbook, every service has a passport, and in an
  incident drill a new engineer finds the cause without help within an agreed time.

**How to decide.** Like the metrics trial in v0.12.0: test before building. Run an incident
drill on one service with an engineer who doesn't know it, and record where they get stuck. If
it's "what does this alert mean" and "where do I look", the additions pay off. If it's access
or business logic, logwarden can't fix that and the scope stays.
