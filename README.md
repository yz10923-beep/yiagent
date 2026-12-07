# yiagent

An incident-triage agent: given an alert, it investigates a microservice system's logs,
metrics and traces in Elasticsearch and reports the root-cause service, the fault type
and the evidence, citing the exact log lines, spans and metrics it used.

It is **measured, not demoed**. A frozen evaluation harness grades every report against
hidden labels from public benchmarks and compares it with the benchmarks' own baselines:

- **[RCAEval](https://github.com/phamquiluan/RCAEval)** (WWW 2025, MIT): RE2 and RE3,
  360 fault-injected failure cases in three microservice systems (Online Boutique, Sock
  Shop, Train Ticket).
- **[OpenRCA](https://github.com/microsoft/OpenRCA)** (ICLR 2025, code MIT), the Bank
  system: 136 failure queries over a bank's telemetry. Its data is used for private
  evaluation only and never redistributed.

**Status (2026-12-07):** RCAEval is done: the final agent was chosen on dev and run once
on the 283 test cases. OpenRCA Bank is in progress: data, grader and agent are built and
measured on dev; next are the Bank test run (once) and deployment. Full log of decisions
and numbers: [docs/ROADMAP.md](docs/ROADMAP.md).

## Results: RCAEval, 283 held-out test cases, run once

The final agent is Claude Sonnet 5.5 with prompt v2 and tools v2, chosen on the dev
split before test was touched. BARO is RCAEval's classical (non-LLM) baseline. "One
call" is the same model, fault guide and report with no tools and no loop: one call over
a fixed summary of the case's telemetry.

| | root cause first (AC@1, 95% CI) | Avg@5 | fault type right | F1 RE2 / RE3 | citations on target | $ / case |
|---|---:|---:|---:|---:|---:|---:|
| BARO | 0.29 (0.24-0.35) | 0.79 | - | 0.15 / 0.00 | 0.29 | free |
| one call | 0.93 | 0.97 | 164/283 | 0.63 / 0.42 | 0.86 | 0.026 |
| **agent** | **0.98 (0.96-0.99)** | **0.99** | **189/283** | **0.75 / 0.40** | **0.93** | **0.041** |

- **Root cause named first in 98% of cases vs 29% for BARO.** Every citation exists in
  the case's data and supports its claim (checked by the grader, never by the agent).
- **The loop earns its cost, but say how much:** most of the step from BARO comes from an
  LLM reading BARO-style statistics, logs and traces together (one call: 0.93). The loop
  adds the cases where the first look misleads (a datastore whose disk I/O spikes from a
  flat baseline; callees slowed with no traces to follow) and 25 more fault types.
- 26 s and 4.5 steps per case on average; 0 infra failures in 283 cases.

## OpenRCA Bank (in progress): 34 dev queries

| | strict accuracy | mean score |
|---|---:|---:|
| random | 0.06 | 0.17 |
| Microsoft's archived RCA-agent (Claude 3.5 Sonnet, same queries) | 0.12 | 0.22 |
| placebo: our agent shown only pre-failure data | 0.00 | 0.07 |
| **our agent (Sonnet 5.5, bank-v1), two runs** | **0.53, 0.56** | **0.62** |

- Graded by OpenRCA's own `evaluate()`; our port reproduces every recorded score of
  Microsoft's archived run (136/136).
- The placebo scores at chance, so the result comes from the failures in the data, not
  from a leak.
- Strong on resource faults (high CPU 0.88, disk I/O 0.75); weak on network latency
  (0.17) and packet loss (0.33). $0.14 a query.
- Not yet run on the 102 test queries; Microsoft's run scores 0.16 strict there.

## What made the difference (ablations on dev)

| change | effect |
|---|---|
| an LLM reading the tool output instead of a fixed rule | top-1 0.31 -> 0.99 (Haiku 5.5); a placebo with only pre-fault data falls to 0.03 |
| prompt v2: how each fault shows in telemetry (from a per-case table of what each fault did) | fault type 31 -> 46 +- 3 of 77; socket faults 0/9 -> 9/9 |
| tools v2 | not separable from run-to-run noise; no gain claimed |
| model: Haiku 5.5 vs Sonnet 5.5 (3 runs each, rule set before the runs) | Haiku 41.7 vs 46.0, less stable: Sonnet kept despite 7x the price |
| model: Opus 5.5 | 54/77 in one run, 2.6x Sonnet's cost: kept as the measured ceiling, not used |
| the loop vs one call | +7.5 fault types on dev, +25 on test; +0.05 top-1 on test |

## How it is measured

- **No label reaches the agent.** RCAEval's case directory names are the labels
  (`re2tt_ts-order-service_cpu_1`); the agent sees opaque ids only. Leakage tests check
  every alert, index name and loaded document over all 360 cases, and a scan of the
  telemetry for fault-injector traces came back clean.
- **A grouped split** (dev 77 / test 283): repetitions of the same injection sit on one
  side; its hash is pinned in a test. Tune on dev, run test once.
- **Every grader has an oracle, a null and a wrong answer**, checked in `make verify`.
- **Reproduce the baseline before using it as the bar:** BARO's port matches the
  paper's published numbers on all six RE2 Train Ticket faults.
- **A harness lock:** scores are refused unless the hash of the graders, labels and
  split matches the one approved by hand.
- **Noise is measured:** runs are not deterministic (the same condition scored 49 and 43
  of 77), so model and prompt decisions use repeats, case-by-case agreement and decision
  rules written before the runs.
- **Infra failures are not scores:** API and Elasticsearch errors are rerun, never graded.

## Limitations

- **Localization is saturated on RCAEval** (0.98-1.00): it no longer separates variants.
  Fault type and OpenRCA are where the agent can still be told apart.
- **Fault-type confusions remain:** memory read as disk (15 of 36 on test), packet loss
  read as delay (11 of 36), and the exact code fault on RE3 (28 of 67), which may not be
  recoverable from telemetry at all.
- **One run per system on test**, while dev runs varied by about 6 of 77 cases.
- **OpenRCA Bank is dev-only so far**, and Microsoft's archived agent used an older model
  (Claude 3.5 Sonnet), so that comparison is not same-model.
- **Not deployed yet.**

## Architecture

```
alert (opaque case id, onset) ─> agent loop (raw Anthropic SDK, ~200 lines, no framework)
   ├─ 7 read-only tools over Elasticsearch, bound to one case: overview,
   │    metric_changes (BARO's robust z), metric_series, search_logs,
   │    trace_stats (per operation), find_spans, trace_tree
   └─ submit_report: ranked root causes, fault type, typed citations
          ─> graders (read the source Parquet, not Elasticsearch): AC@k, fault F1,
             citation grounding, cost and steps
```

Python 3.12, `mypy --strict`, ruff; Elasticsearch 9.1 in Docker; append-only message
history for prompt caching; every run writes trajectories, transcripts and spans. The
LLM, tracing and context layers come from [kama](https://github.com/yz10923-beep/project-1),
an earlier project (see [VENDORED.md](VENDORED.md)).

## Reproduce

Runs on a 4-vCPU / 8 GB Linux VM; setup step by step in [docs/SETUP.md](docs/SETUP.md).

```bash
uv sync && make verify                     # lint, mypy --strict, unit tests
make es-up && make es-test                 # local Elasticsearch
uv run yi data fetch && uv run yi data load --split dev   # RCAEval into Elasticsearch
uv run yi eval baseline baro --split dev   # the classical baseline (free)
uv run yi agent run --split dev --prompt v2 --tools v2    # the final agent (paid)
```

## Data and licences

RCAEval (MIT) is downloaded from Hugging Face; the BARO port keeps its licence in
`LICENSES/`. OpenRCA's code is MIT; its Bank data has no stated licence, so it is used
for private evaluation only and nothing from it is committed. No benchmark data is in
this repository.
