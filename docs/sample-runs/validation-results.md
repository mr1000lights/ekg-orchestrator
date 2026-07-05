# Validation results — orchestrator run against the 3 fixture repos

This is a real run of the master prompt (v1.1) against the three fixtures in
[enterprise-pipeline-fixtures](../../../pipeline-fixtures), graded against their answer keys.
Included here as evidence the phase gates behave as designed, not just as a demo.

| Repo | Expected band (answer key) | Actual score | Gate outcome | Correct? |
|---|---|---|---|---|
| ecommerce-small | 78-88% (Robust/Moderate boundary) | **78%** | No overhaul, micro-optimizations only | ✅ |
| supply-chain-medium | 62-72% (Moderate Debt) | **72%** | No overhaul, micro-optimizations only | ✅ |
| payments-complex | 40-55% (Critical Flaws) | **44%** | HLD Architect triggered | ✅ |

## What each run found

**ecommerce-small (78%)** — correctly identified the orphaned `legacy_email_export_dag` and
the missing-retry gap on `inventory_sync_dag`, and correctly did NOT flag anything as fatal.
The fork/join lineage (orders/catalog/inventory → enrichment → fact_orders + dim_product →
sales_summary) was traced exactly, with zero `[UNCERTAIN_LINK]`s — every referenced table had
a matching DDL.

**supply-chain-medium (72%)** — correctly traced the bidirectional undocumented cross-scheduler
coupling between Control-M's inventory batch and Airflow's `warehouse_utilization_dag`, and
correctly judged it as acyclic (a linear chain crossing schedulers twice, not a loop) —
reliability debt, not structural risk. This was the key test case for over-eager rewrite
recommendations, and the gate held.

**payments-complex (44%)** — correctly triggered the HLD Architect and proposed a targeted fix
for each of the three seeded flaws (break the circular dependency via a versioned feedback
partition; decompose the monolith using the fork/join pattern already proven in-repo; collapse
the four redundant staging tables) while explicitly preserving Control-M for regulatory
settlement and the existing fork/join pattern — not a platform rewrite.

**One correction worth noting**: the payments-complex answer key originally described the
fraud_scoring/reconciliation circular dependency as "currently lagged, becomes circular only if
tightened." The Durability Assessor caught that the seeded schedules (`fraud_scoring_dag` every
10 min vs `reconciliation_dag` hourly) already make it a present-tense structural risk, not a
future one — a case where the tool's scrutiny of the actual files caught an inconsistency in
the test design itself. See the answer key's correction note for detail. This is included here
deliberately: a synthetic benchmark is only useful if you're honest when it's wrong.

## Model routing used

Phases 1, 2, and 4 ran on the default model (Sonnet). Phase 3 (Durability Assessor) and the
HLD Architect ran as a separate sub-agent pass on a higher-reasoning model (Opus), per the
model-routing guidance in the master prompt — deliberately kept as a smaller, scarcer resource
rather than the default for every phase.
