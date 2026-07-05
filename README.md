# Enterprise Knowledge Graph Orchestrator

A prompt-driven system that reads a data pipeline's scheduler configs (Control-M XML, Airflow
DAGs), source/target DDLs, and target format configs, and turns them into a navigable knowledge
graph — topology, source-to-target lineage, an audit-able architecture durability score, a
Day-1 onboarding narrative, and an instant blast-radius report for any proposed change. No
custom software to install: it's a structured prompt (see [`master_prompt_v1.md`](./master_prompt_v1.md))
designed to be run by an LLM agent against your own repo.

## The problem

New engineers on a 1-2 year old pipeline usually learn it the same way: read the code, trace
jobs by hand, whiteboard the dependency tree, and sit through a reverse-KT presentation from
whoever's leaving. That takes days to weeks per person. Then, when someone proposes an
enhancement, the blast radius gets estimated by memory and gut feel — and the gaps show up
later, in QA or production.

![Before vs after](docs/diagrams/before-after.svg)

## The approach

Four phases, run in order, each with a narrow job:

1. **Topology** — parse scheduler configs, build the trigger → job dependency tree, tag every
   node (`DEPENDENT` / `INDEPENDENT` / `FORK/PARALLEL` / `JOIN/SYNCHRONIZATION`), and surface
   structural anomalies (orphaned jobs, dead-end watchers) immediately.
2. **Lineage** — overlay the topology with the actual data entities each job reads and writes,
   from initial source through staging to final target, following:
   `[Trigger] -> KICKS_OFF -> [Job] -> EXECUTES -> [Script] -> READS/WRITES -> [Data Entity]`
3. **Durability scoring** — score the architecture 0-100%, gated so that a High-Level Design
   proposal is generated **only if the score is below 60% due to a named, fatal flaw** — never
   as a "here's what modern looks like" exercise. A working system encodes real institutional
   knowledge; the default assumption is that it's fine, not that it needs a rewrite.
4. **Onboarding + risk radar** — a Day-1 narrative for new engineers, and for any proposed
   change, the exact files/jobs/tables that break plus a step-by-step safe-implementation
   checklist.

A fifth capability, the **Feedback Agent**, runs continuously: it takes user corrections to any
prior output and applies them as a targeted diff, never a full re-run, unless the correction
actually invalidates the whole phase.

### Why the durability score is scored *before* any redesign is proposed

This is the single most important design decision in this project. It's tempting for any
"architecture review" tool to always find something to modernize — that's a way of looking
useful, but it erodes trust and wastes the real value already built into a working system over
1-2 years of production use. The gate forces the opposite default: prove the flaw is fatal
first, then propose the minimum fix for that flaw, not a platform rewrite.

## Architecture

```mermaid
flowchart TD
    A[Scheduler configs<br/>Control-M XML / Airflow DAGs] --> T[Topology Agent]
    B[Source / target DDLs<br/>+ transform scripts] --> L[Lineage Agent]
    T --> L
    L --> D[Durability Assessor<br/>independent pass, judges structure only]
    D -->|score >= 60%| M[Micro-optimizations only<br/>no overhaul]
    D -->|score < 60%, named fatal flaw| H[HLD Architect<br/>targeted remediation, states what's preserved]
    L --> O[Onboarding Oracle]
    L --> R[Risk Radar<br/>blast radius + checklist]
    U[User correction] --> F[Feedback Agent<br/>targeted diff, not a re-run]
    F -.-> T
    F -.-> L
    F -.-> D
```

Model routing: Topology, Lineage, Onboarding, and Risk Radar run on a standard model. Durability
Assessor and the HLD Architect are routed to a higher-reasoning model as an independent pass —
deliberately kept scarce rather than the default, see the master prompt's Model Routing section.

## Instructions

**Input**: any repository containing scheduler definitions, source/target DDLs, and the actual
transform scripts/SQL the jobs invoke (not just job names — a lineage tool needs to see what a
job *does*). Point the orchestrator prompt at any repo of your choice — your own, or one of the
three synthetic fixtures in [enterprise-pipeline-fixtures](https://github.com/mr1000lights/enterprise-pipeline-fixtures).

**Output**: a topology map, a source-to-target lineage graph, a durability score with visible
reasoning, an onboarding narrative, and (on request) a blast-radius report for a proposed
change — plus a High-Level Design only if the score crosses the fatal-flaw threshold.

### Quickstart

1. Open [`master_prompt_v1.md`](./master_prompt_v1.md) and use it as your system/project prompt
   in Claude (or another capable LLM agent) with file access to the target repo.
2. Ask it to run Phase 1 + Phase 2 against your repo. Review the topology and lineage output.
3. Ask it to run Phase 3. If you're on a plan with tiered model access, switch to your
   highest-reasoning model for this step (or route it to a sub-agent on that model) — this is
   the one judgment call worth paying for.
4. If the score is ≥60%, you're done — read the micro-optimizations. If <60%, review the HLD
   for the named fatal flaw(s).
5. Ask Phase 4a for an onboarding summary, or Phase 4b with a specific proposed change for a
   blast-radius report.

### Before / after — see it work

The three fixtures in `enterprise-pipeline-fixtures` were run through this exact process.
Results, including the diagrams below, are in
[`docs/sample-runs/validation-results.md`](docs/sample-runs/validation-results.md).

| Fixture | Topology (sample output) | Result |
|---|---|---|
| ecommerce-small | ![topology](docs/diagrams/ecommerce-small-topology.svg) | 78% — no overhaul required |
| supply-chain-medium | ![topology](docs/diagrams/supply-chain-medium-topology.svg) | 72% — no overhaul required |
| payments-complex | ![topology](docs/diagrams/payments-complex-topology.svg) | 44% — HLD triggered for 3 named flaws |

## Contributing

Contributions welcome — new phases (append, don't rewrite existing ones — see the master
prompt's Extension Log convention), new agent roles, improvements to the durability rubric, or
test runs against additional fixture repos. See `CONTRIBUTING.md`.

## License

MIT — see `LICENSE`.
