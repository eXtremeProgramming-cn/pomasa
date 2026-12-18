# Work Unit Declaration

**Category**: Observability
**Necessity**: Required

## Problem

How does a MAS declare its static structure and divide its work into runs without losing execution history on reruns?

Different MASes divide work differently: a monitoring MAS runs once per date, an index MAS once per country, a research MAS possibly once overall. Without a declared division, a UI cannot list what there is to run, what has run, and what remains.

At the same time, equating a research-object "unit" directly with a single run directory introduces two operational failures:

1. **Destructive reruns**: re-running a `single` MAS in `workspace/` or re-running country `brasil` in `workspace/brasil/` overwrites `run.json` and prior stage outputs in place, destroying audit history and data lineage ([QUA-03](./QUA-03-verifiable-data-lineage.md)).
2. **Asymmetric directory depth**: placing `single`-mode stages at `workspace/01.scan/` (depth 1) and `multi`-mode stages at `workspace/brasil/01.scan/` (depth 2) forces blueprints and tooling to branch on `work.mode`, and causes stage folders (`01.overview/`) under `workspace/` to collide visually with unit folders.

## Context

This pattern applies to the following scenarios:

- A MAS is executed repeatedly, or as a batch of independent instances
- Repeated execution occurs over an axis (time, entity, partition)
- A UI must list runnable units and their state

## Forces

- **Uniform mechanism vs Diverse axes**: the machinery should be one, while the axis varies
- **Planned vs Discovered**: units may be known ahead (a static country list) or only found during execution (an early stage enumerates them)
- **Grouping axis vs Execution history**: researchers group work by research object (country, date, or whole system), yet need to run any object multiple times (fresh reruns, parameter comparisons) without clobbering prior outputs

## Solution

**The MAS descriptor `pomasa.json` declares static stage contracts, language settings, and a `work` section. Under `workspace/`, separate the grouping axis from execution instances into two orthogonal levels: a *work unit* (`{unit}`, the research-object folder; `default` in `single` mode) and a *task* (`{task_id}`, one self-contained pipeline execution under `workspace/{unit}/{task_id}/`).**

### Full MAS descriptor schema (pomasa.json)

Written at generation time and recomputed whenever blueprints change at design time:

```json
{
  "schema_version": "obv-1",
  "id": "sos-digital-index",
  "name": "Digital Sovereignty Index Assessment",
  "description": "Country-by-country digital sovereignty assessment",
  "created_at": 1758000000000,
  "language": {
    "blueprint": "Chinese",
    "report": "Chinese"
  },
  "patterns": [
    { "id": "COR-01", "name": "Prompt-Defined Agent", "necessity": "required" },
    { "id": "OBV-02", "name": "Work Unit Declaration", "necessity": "required" }
  ],
  "work": {
    "mode": "multi",
    "dimensions": ["country"],
    "units": [
      { "key": "brasil", "kind": "country" }
    ],
    "units_index": "units.json",
    "unit_layout": "workspace/{country}"
  },
  "stages": [
    {
      "index": 0,
      "id": "orchestrator",
      "title": "Orchestrator",
      "agent_file": "agents/00.orchestrator.md",
      "kind": "orchestrator",
      "contracts": []
    },
    {
      "index": 1,
      "id": "country_enum",
      "title": "Country Enumerator",
      "agent_file": "agents/01.country_enum.md",
      "kind": "stage",
      "contracts": []
    },
    {
      "index": 2,
      "id": "deep_research",
      "title": "Deep Researcher",
      "agent_file": "agents/02.deep_researcher.md",
      "kind": "stage",
      "contracts": [
        {
          "id": "assessment",
          "title": "Country Assessment",
          "shape": "single-file",
          "format": "markdown",
          "path_glob": "02.deep_research/assessment.md",
          "index_path": "02.deep_research/index.json",
          "schema": ["id", "title", "summary", "file"]
        }
      ]
    }
  ]
}
```

Top-level descriptor rules:

- `id`: canonical MAS slug matching the directory name (consumers may tolerate `mas_id` as an alias).
- `language`: declares `blueprint` (the language of `agents/*.md` and runtime dispatch prompts) and `report` (the deliverable language). Recording both prevents a host UI locale from drifting subagent reasoning away from the blueprint language.
- `stages`: ordered stage list. `index: 0` with `kind: "orchestrator"` identifies the orchestrator blueprint (`contracts: []`); execution stages use `kind: "stage"`, a real MAS-root-relative `agent_file` path (consumers may tolerate `agent` or bare filenames under `agents/`), and aggregated `contracts` ([OBV-01](./OBV-01-observable-artifact-contract.md)).

### work section

Field meanings:

- `mode`: `single` (one logical grouping unit `default`) or `multi` (grouped by research object)
- `dimensions`: physical meaning of the unit key, e.g. `["country"]`, `["date"]`. Multiple dimensions nest: `["country", "year"]`
- `units`: pre-declared unit list, or `null` when units are enumerated at run time. Each entry is `{ "key": "<slug>", "kind": "default" | "date" | "country" | "entity" }` (plain string slugs remain valid shorthand). Keys are lowercase `[a-z0-9][a-z0-9._-]*`; consumers deduplicate entries that appear in both `work.units` and `units_index`
- `units_index`: file, relative to the MAS root, where a runtime enumeration stage writes discovered units
- `unit_layout`: glob template that locates unit grouping directories

The minimal form of `single` mode:

```json
{
  "work": { "mode": "single" }
}
```

### Layout (Unit × Task two-level sandbox)

```
<mas>/
├── pomasa.json
├── agents/
├── references/
├── units.json                  # optional: run-time enumeration result
└── workspace/
    ├── default/                # single mode (or uncategorized runs)
    │   └── <task-id>/          # one self-contained pipeline execution (task root)
    │       ├── run.json        # see OBV-03
    │       ├── wip/            # run-private scratch notes
    │       └── NN.<stage>/     # stage outputs + index.json (OBV-01)
    ├── brasil/                 # multi mode: kind=country grouping unit
    │   ├── 20260909-131415/    # initial run
    │   └── 20260909-140000/    # fresh rerun = new task directory, prior run preserved
    └── 2026-09-09/             # multi mode: kind=date grouping unit
        └── 20260909-131415/
```

- **Unit** = grouping folder (`default`, entity slug, or ISO date `YYYY-MM-DD`).
- **Task** = one complete pipeline run under a unit (`workspace/{unit}/{task_id}/`, typically timestamped `YYYYMMDD-HHmmss` or a semantic run slug). The **task root** is the execution sandbox: `run.json`, run notes (`wip/`), and all stage directories (`NN.<stage>/`) resolve relative to it.
- **Non-destructive reruns**: starting a fresh rerun allocates a new `<task-id>` directory under the same unit instead of overwriting an earlier run.
- **Legacy flat-layout compatibility**: existing flat directories where `run.json` sits directly at `workspace/run.json` or `workspace/{unit}/run.json` (with no `<task-id>` subdirectories) remain valid legacy task roots (`default/legacy` or `{unit}/legacy`) for read-only inspection and one-off CLI runs. Stage-named directories (`^\d{2}\.`) directly under `workspace/` belong to legacy flat runs and must never be treated as grouping units.

### Unit enumeration

- Pre-declared: `units` lists keys; a run can target one unit or all.
- Discovered: an enumeration stage writes `units_index`. Units listed there but without a directory yet are in the "planned, not run" state, which a UI shows as a remaining workload.

## Consequences

### Benefits

- The run axis is a declared property of the system, not a hardcoded shape
- Meaningful unit keys (country, date) replace opaque run ids at the grouping level, while per-task directories preserve non-destructive rerun history
- Uniform two-level `workspace/{unit}/{task_id}/` depth across `single` (`default`) and `multi` modes simplifies path resolution and sandbox isolation
- Batch runs across units map directly onto parallel execution ([BHV-03](./BHV-03-parallel-instance-execution.md))

### Liabilities

- Generation must elicit the run plan from the user
- Multi mode adds a directory level and enumeration mechanics

## Implementation Guidelines

- The generator writes `pomasa.json` in the same pass as the blueprints. Blueprint Artifact declarations (OBV-01) are the authoritative source; the descriptor aggregates them. Recompute the descriptor whenever blueprints change.
- At generation time ask: run once as a whole, or separate isolated runs each for one research object (by country, by date, ...); default to single unless the problem implies repetition
- Give units meaningful keys, preferring the axis value itself over generated ids
- For date axes, the natural new-run key is "today" unless a specific period is given

## Examples

- **Country index**: `multi`, dimensions `["country"]`, units enumerated by stage 1 into `units.json`; UI shows "112 enumerated, 34 run", with each run stored under `workspace/<country>/<task-id>/`.
- **News digest**: `multi`, dimensions `["date"]`, no pre-declared units; "run new issue" creates `workspace/2026-08-28/<task-id>/`.
- **Research report**: `single`; runs execute under `workspace/default/<task-id>/`, so re-running after blueprint edits keeps the earlier draft run intact for comparison.

## Related Patterns

- [Parallel Instance Execution (BHV-03)](./BHV-03-parallel-instance-execution.md): batch execution of a multi-MAS
- [Cumulative Project Library (BHV-07)](./BHV-07-cumulative-project-library.md): shared raw-material library across units and tasks
- [Workspace Isolation (STR-03)](./STR-03-workspace-isolation.md): design-time MAS root vs run-time task-root write confinement
- [Observable Artifact Contract (OBV-01)](./OBV-01-observable-artifact-contract.md): contract paths resolve relative to the task root
- [Run Manifest (OBV-03)](./OBV-03-run-manifest.md): each task root carries its own `run.json`

## Checklist

- [ ] `pomasa.json` carries the full descriptor (`id`, `language`, `work`, `stages`) and is recomputed when blueprints change?
- [ ] The `single`/`multi` choice reflects the problem, not the default?
- [ ] Units are either pre-declared (`{ key, kind }` or slug) or enumerable via `units_index` at run time?
- [ ] Unit keys are normalized meaningful axis values (`default` for `single` mode)?
- [ ] Execution targets a self-contained task root `workspace/{unit}/{task_id}/` so reruns do not overwrite prior runs?