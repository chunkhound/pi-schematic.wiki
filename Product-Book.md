# Product Book

> **Status: draft for review.** Assembled from the baseline below. Content is complete across
> nine chapters; the drift plan is method-only until the operator confirms the target state.

An **observable-behaviour reference** for `pi-schematic`, written so that any future change can
be expressed as an explicit **drift** from current behaviour to intended behaviour. The book
describes the product as an operator or the agent-as-user experiences it — not the internal
implementation.

## Baseline and provenance

- **Baseline:** `pi-schematic` @ **`48b5241`** (`main`, 2026-09-28), package version `0.6.0`.
- **Grounding:** every behaviour row cites `file:line` at that revision; all citations were
  range-checked against the worktree. Internal identifiers are named only when they are part of
  the product contract.
- **Size:** 9 chapters, 399 atomic behaviour rows.
- **Deep code inventory:** [`docs/notebook.md`](https://github.com/chunkhound/pi-schematic/blob/docs/notebook-product-book/docs/notebook.md)
  (`NB-*` rows) is the implementation-level companion for the notebook subsystem.

## How to read this book

Each chapter is a flat table of **atomic, observable behaviours**, one per row:

| Field | Meaning |
| --- | --- |
| `ID` | `PB-<AREA>-<nn>`. Stable across edits: never renumber or reuse an ID. |
| Behaviour | One observable statement about current behaviour, phrased product-first. |
| Evidence | `file:line` (or `file:line-line`) at `48b5241`. |

A **drift vector** is one row-anchored change record that maps a baseline row to its target:
`op ∈ {MODIFY, ADD, REMOVE, KEEP}`, with `from` = this row's behaviour, `to` = the desired
behaviour, `why`, and `acceptance`. Because rows are atomic and numbered, a vector has an
unambiguous anchor and the baseline/target pair is directly diffable. If behaviour changes,
update the row **in place**; when a row is removed, keep its ID visible in the drift plan rather
than deleting it from history.

## What the product is

Coding agents degrade as context grows — often **far from the token limit**, because the region
the model uses well is roughly the first ~30% of the window (the practical **primacy zone**).
The common industry response manages context **around** the model: auto-compact at a token
threshold, a manual `/compact`, or a manual reset, all of which are lossy summarization passes
the agent does not control ([why.md](https://github.com/chunkhound/pi-schematic/blob/main/docs/why.md)).

`pi-schematic` gives the **agent** tools to manage its own context instead. Four primitives:

| Move | Primitive | Prevents |
| --- | --- | --- |
| **Isolate** | Spawn | Noisy subtasks polluting the parent context |
| **Remember** | Notebook | Losing reusable knowledge across deliberate cuts *in the same task* |
| **Compact** | Handoff | Waiting on late auto-summarize or one mixed summary blob |
| **Guard** | Readonly | Accidental edits during research and planning |

The notebook is deliberately **task/work-stream-scoped**, not a forever memory: re-derivable
code facts are a discardable cache, while user guidance, decisions, design, and scope are kept
and refreshed for the life of the stream. Divergent model choices are held in **Model Groups**,
so a workflow names a role while the provider/model behind it stays replaceable. Whole
procedures are saved as **prompts and skills**, with declarative frontmatter policy for model,
thinking, and readonly. Pressure is surfaced as **advisory** bands — "awareness, not autopilot".

## Chapters

| # | Chapter | Scope |
| --- | --- | --- |
| 1 | [Spawn — Delegation in Clean Contexts](Product-Book-Spawn) | `spawn` tool contract, child inheritance, group/capability routing, results and cancellation |
| 2 | [Notebook — Short-Lived Shared Memory](Product-Book-Notebook) | page/topic model, persistence and branch scoping, transactional discard, limits |
| 3 | [Handoff — Deliberate Context Boundaries](Product-Book-Handoff) | instruction-vs-preparation split, eligibility, delivery, recovery, readonly interaction |
| 4 | [Model Groups — Roles Independent of Providers](Product-Book-Model-Groups) | configuration and scopes, `/model-groups` manager, capabilities, spawn routing |
| 5 | [Readonly — Research Guardrail](Product-Book-Readonly) | toggles and retention, tool/shell enforcement, platform sandboxing, limits |
| 6 | [Workflows — Repeat the Procedure, Not the Steering](Product-Book-Workflows) | saved prompts/skills, frontmatter policy contract, resolution timing and failures |
| 7 | [TUI & Observability](Product-Book-TUI) | status indicators, overlays, spawn rendering, inline tool output, UI-safe diagnostics |
| 8 | [Context Awareness — Advisory Pressure & the Primacy Zone](Product-Book-Watchdog) | pressure bands and nudges, the teaching surface injected before an agent starts |
| 9 | [Install, Lifecycle & Compatibility](Product-Book-Lifecycle) | install and runtime requirements, hooks, session state, config paths, compatibility limits |

## Compatibility at a glance

From the baseline's own limits (see the relevant chapters for evidence):

| Area | Current behaviour |
| --- | --- |
| **Runtime** | Requires Pi 0.84.1+ and Node.js 22.19.0+. The documented install also disables Pi's built-in compaction so handoff owns deliberate restarts. |
| **Delegation** | Children return condensed results and cannot spawn or handoff. No worktree isolation and no per-child granular tool policy. |
| **Group routing** | A known group samples uniformly **with replacement** from authenticated, usable entries. There is no weighting, no-repeat selection, health routing, retry/failover, or optimizer. |
| **Context & cache** | Spawn creates a separate child context; handoff starts a new input prefix. A model/provider switch starts a different cache; the extension creates cache-aware boundaries but does not configure provider cache TTLs. |
| **Memory** | Notebook pages are branch- and work-stream-scoped, survive handoff, and clear with `/new`; they are not forever memory. Handoff can transactionally discard stale pages. |
| **Guardrail** | Readonly blocks write/edit and guards bash; OS sandboxing exists on macOS/Linux when the binary is present, otherwise classifier only. Windows is classifier-only. It is a coding guardrail, not a hardened security boundary. |

## Cross-cutting conformance notes

Points where shipped documentation and verified baseline behaviour disagree. These are recorded
as observations, not fixes.

- **Modality names** — the baseline supports `text`, `image`, and `reasoning` as Model Group
  modalities (`model-groups/types.ts:4-6`; the `spawn` constraints schema accepts all three),
  while the README states that modalities "today" means `text` and `image` only
  (`README.md:130`). The code is the baseline; the README is narrower than the product.
- **Handoff's short description** — the tool snippet frames handoff as "pivot to a new topic",
  while the docs also frame it as "start the next phase with a directed prompt"
  (`handoff/tool.ts:275`, `README.md:124`); two framings coexist.
- **Safety rules vs. diagnostics** — the repository rule forbids extension-host `console.*`,
  but `runtime-singletons.ts` emits `console.warn` on a guarded re-registration path
  (`runtime-singletons.ts:76-90`). The path is exceptional (test harness / late re-registration),
  so production exposure is low.

## Known gaps and open questions (aggregated)

Confirmed unintended or undocumented behaviour surfaced by the chapters. These are candidates
for a future drift plan, not commitments:

- **Notebook — silent clipping:** a capped write can report success without revealing that its
  tail was dropped; an oversized first line can create an empty page while reporting success;
  clipped and complete content are indistinguishable from the 80-character preview.
- **Context awareness — 70% copy drift:** the changelog says the 70%+ tier warns that automatic
  compaction may trigger soon, but the current default nudge says only that topic discipline is
  urgent (`CHANGELOG.md:149-150`, `watchdog.ts:63-72`).
- **Handoff — recovery observability:** no product-visible timeout or attempt counter exists for
  successor recovery; only the required-handoff cancellation (5 turns) surfaces.
- **TUI — unsafe diagnostic path:** the guarded `console.warn` above is the one surfaced
  exception to the no-stdout/stderr rule.

## Drift plan

Reserved. Per the "How to read" section, each planned change becomes one row-anchored vector:
`{ op, anchor, from, to, why, acceptance }`, where `anchor` is a `PB-<AREA>-<nn>` row ID and
`from` restates that row's baseline behaviour. The plan is kept separate from this baseline so
the baseline can be read without proposals; the chapters' "Known gaps" sections mark the
sharpest candidates.
