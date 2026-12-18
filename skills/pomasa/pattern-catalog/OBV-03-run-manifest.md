# Run Manifest

**Category**: Observability
**Necessity**: Required

## Problem

How do humans and UIs know a run's progress, and how do they see it after the run is over? Where does the durable, runtime-agnostic record of a run live?

Session transcripts are runtime-specific and ephemeral. File timestamps tell a story only in retrospect. A UI needs coarse, authoritative, restart-proof state: which stage is active, which completed, which failed, and when.

## Context

This pattern applies to the following scenarios:

- A run executes under an intelligent runtime (Claude Code, DSH, ...) that may be restarted
- A UI shows per-stage progress and run history
- Audits need a run record independent of the runtime

## Forces

- **Live precision vs Durable truth**: runtime events are live but perishable; a state machine is coarse but stable
- **Agent-maintained vs Host-maintained**: the MAS knows its own stages; a host could observe them, but only for one runtime

## Solution

**Each task root (`workspace/{unit}/{task_id}/`, or a legacy flat unit root) carries `run.json`, a stage-level state machine maintained incrementally by the orchestrator at stage boundaries. It stores run metadata, execution mode, and per-stage status; artifact listings are left to the stage indexes ([OBV-01](./OBV-01-observable-artifact-contract.md)).**

### run.json schema

```json
{
  "schema_version": "obv-1",
  "mas_id": "sos-digital-index",
  "unit": "brasil",
  "task": "20260909-131415",
  "mode": "fresh",
  "created_at": 1758000000000,
  "status": "running",
  "trigger": "ui",
  "runtime": "dsh",
  "runtime_session_id": "sess-123",
  "stages": [
    {
      "index": 2,
      "id": "deep_research",
      "status": "active",
      "started_at": 1758000001000,
      "finished_at": null
    }
  ]
}
```

- Run `status`: `queued | running | completed | failed | aborted`
- Run `mode`: `fresh | continue` (optional; defaults to `fresh` when omitted)
- Stage `status`: `waiting | active | completed | failed | skipped | aborted`

### Run modes: fresh vs continue

Generated orchestrator blueprints should support two execution modes against a task root:

1. **`fresh` (clean run)**: executes inside a newly created (or explicitly wiped) task root from the first stage. To preserve history, rerunning a unit should allocate a new `task` directory (`workspace/{unit}/{new_task_id}/`) rather than overwriting a completed task's `run.json` in place.
2. **`continue` (incremental continuation / directed rework)**: executes inside an existing task root, preserving artifacts already on disk. Given a researcher instruction (or resuming after an interrupted stage), the orchestrator inspects `run.json` and each stage's `index.json`, keeps unaffected `completed` stages intact, transitions only target and dependent downstream stages through `active` → `completed` (updating their timestamps and stage indexes), and re-closes `run.json`.

### Maintenance protocol

1. On run start (`fresh`) or resume (`continue`), the orchestrator writes or re-opens `run.json` (`status: "running"`).
2. At each stage boundary (enter, complete, fail, skip), it updates that stage's entry.
3. On run end, it sets the terminal run `status` and closes timestamps.

Index maintenance (OBV-01) belongs to the stage agents; `run.json` maintenance belongs to the orchestrator. The generated orchestrator blueprint must carry this protocol as part of its own behavior.

### Degradation and dead-session reconciliation

- **Host backfill (optional)**: a runtime host may backfill `run.json` from observed session events when the MAS lags in writing it. This is a fallback, not the primary mechanism; runtimes without a host observer rely directly on the MAS.
- **Dead-session reconciliation**: if an orchestrator process crashes or is killed mid-run, `run.json` on disk may remain stuck at `status: "running"` (with a stage in `"active"`). Any runtime host or viewer with access to session liveness must reconcile `"running"` + dead session as `"failed"` (orphaned run) rather than displaying `"running"` indefinitely.

## Consequences

### Benefits

- Run progress is restart-safe and runtime-agnostic
- History and audit are plain files, copied with the unit
- UI state derives from files, never from session text

### Liabilities

- Administrative writing costs the orchestrator a few extra actions
- run.json lags real time by one stage boundary; a live pulse requires the runtime event stream

## Implementation Guidelines

- Do not duplicate index entries into `run.json`; the stage index is the single source for artifacts
- Keep `run.json` small: run metadata plus stage transitions
- Keep all run-time writes (`run.json`, optional `events.jsonl`, run notes `wip/`, stage outputs) strictly inside the active task root (see [STR-03](./STR-03-workspace-isolation.md))
- Optional: an `events.jsonl` per task root for finer traces and richer history

## Examples

A three-stage research run: stage 1 completes, stage 2 goes active. The UI renders stage lights from run.json and artifact cards from the stage indexes; the live panel shows the current agent from session events.

## Related Patterns

- [Observable Artifact Contract (OBV-01)](./OBV-01-observable-artifact-contract.md): artifact instances live in stage indexes
- [Work Unit Declaration (OBV-02)](./OBV-02-work-unit-declaration.md): every task root under a work unit has one `run.json`
- [Workspace Isolation (STR-03)](./STR-03-workspace-isolation.md): run-time writes stay confined to the task root
- [Intelligent Runtime (COR-02)](./COR-02-intelligent-runtime.md): the orchestrator interprets the maintenance protocol
- [Verifiable Data Lineage (QUA-03)](./QUA-03-verifiable-data-lineage.md): run timestamps support lineage

## Checklist

- [ ] Every task root carries `run.json` (with `unit` and `task` recorded)?
- [ ] Orchestrator updates `run.json` at stage boundaries in both `fresh` and `continue` modes?
- [ ] `run.json` holds only the state machine, not artifact lists?
- [ ] Run and stage status enums are respected, and dead `"running"` sessions are reconciled as `"failed"`?
- [ ] Live pulse, if any, comes from session events rather than more frequent `run.json` writes?