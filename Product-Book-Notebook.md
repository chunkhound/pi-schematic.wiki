# Notebook — Short-Lived Shared Memory

> **Part of the [Product Book](Product-Book).** Baseline of observable product behaviour at `pi-schematic` @ `48b5241` (`main`, 2026-09-28).

The notebook is `pi-schematic`'s shared, deliberately short-lived memory. It gives the agent a small set of named Markdown pages it can write, read, and list while working, so that decisions and other hard-won knowledge survive deliberate context cuts *inside one task*. It is not a long-lived memory product: pages belong to the current work stream and disappear with it. For a code-cited, implementation-level inventory of the same subsystem, see [`docs/notebook.md`](https://github.com/chunkhound/pi-schematic/blob/docs/notebook-product-book/docs/notebook.md).

## 1. Pages, topics, and why the notebook is short-lived

A notebook is a set of agent-named pages, where each name maps to one Markdown body. Pages are scoped to the active session branch and work stream rather than providing forever memory. The product doctrine states the split plainly: re-derivable code facts are discardable cache material to be dropped at handoff, while non-recoverable user guidance, learned approaches, design, task scope, and working memory are kept and refreshed. That is the whole point of coupling memory to the task instead of building an archive that rots — a page is working state, not a durable record. When the session ends, `/new` clears both the pages and the active topic, so the next piece of work starts clean.

## 2. Writing and refining pages

The agent writes with `notebook_write`, which requires a string `name` and a string `content`. Names are kebab-case by preference, described as stable, subject-oriented identifiers. Writing to a name that already exists replaces its whole body, so a same-name write is a refinement rather than an append or merge — this is how a page is expected to evolve as understanding improves. Writes are serialized, so competing same-name writes take effect in completion order. A successful write reports `Saved notebook page "<name>".` and includes the current page list, letting the agent confirm what now exists.

Writing has honesty limits worth knowing. Content is head-truncated at the first of 2,000 lines or 50 KiB, keeping the beginning rather than the tail. That truncation is silent: the saved result does not say the content was clipped. In the extreme, if the first line alone exceeds 50 KiB, the persisted body is empty and the write still reports success. No page-count cap and no accumulated-page-size warning is exposed anywhere. The cap is mentioned only as `Truncated at 50KB / 2000 lines.` in the tool's parameter description, which does not state the direction or the silence.

## 3. Reading and listing pages

Reading is symmetric and cheap. `notebook_read` requires a page `name` and, for an existing page, returns its full stored body between `--- <name> ---` delimiters. Reading a missing page does not throw; it reports `Notebook page "<name>" not found.` and returns the current page list. `notebook_index` takes no parameters and lists pages alphabetically as a name plus a first-line preview, or shows `(empty)`. A preview is the page's first line capped at 80 characters; a longer line shows 77 characters followed by `...`. The index therefore carries names and one line each, never bodies.

Because a preview is a display limit, not a completeness check, a clipped page and a complete page can look identical in the index. A stale or reset child attempting notebook access receives `Spawn invalidated by reset.` rather than silently reading stale pages.

## 4. The active topic and what the operator sees

A topic names the current semantic frame — the subject the work stream is about. The agent sets one with `notebook_topic_set`, which requires a string `topic`. A topic is normalized by trimming, lowercasing, replacing non-alphanumeric runs with `-`, trimming edge dashes, and limiting the result to 80 characters; one that normalizes to empty is rejected with `Notebook topic cannot be empty.` With no active topic, the tool establishes an agent-sourced topic and reports its normalized value. Setting the same normalized topic again is a no-op that reports it is already set.

A topic is not agent-replaceable. `notebook_topic_set` cannot change an existing topic; it directs the agent to hand off instead, and a human-set topic is authoritative — the tool's rejection explicitly says it cannot override one. The operator's own entry points are the commands. `/notebook <topic>` sets a human-sourced topic, and when it changes an existing topic the UI warns that this is a likely task boundary and recommends handoff before continuing. `/notebook` without an argument opens a UI page selector when a UI is available; selecting a page shows at most its first 500 characters, followed by `...` when clipped.

The status bar keeps this state visible: `🧭 <topic>` when a topic is set, dim `🧭 -` when none is, and `📒 N` for the page count, or dim `📒 0` when empty so notebook availability stays discoverable. A successful handoff clears the active topic, requiring the next context to establish a fresh semantic frame. As with the index preview, the 500-character overlay is a display limit, so clipped and complete pages can be hard to tell apart from the UI alone.

## 5. Continuity across branches and handoff pruning

Pages survive handoff and resume within the same work stream because they are stored in session custom entries. Page content is stored durably with its committed generation, so a resume reconstructs the newest committed version rather than an abandoned one. Committing a generation makes the current page set visible, and a newer committed generation supersedes earlier ones. On session start and on session-tree navigation, the visible notebook is reconstructed from the active branch: reconstruction scans page entries newest-to-oldest and retains only pages in the committed generation. Navigating to another branch therefore shows that branch's pages without cross-contamination, and returning to an earlier branch restores its state.

Handoff is also the moment for pruning. The handoff tool accepts optional `discardPages` page names to remove stale pages, since a page that has drifted is worse than a missing one. Requested discards are staged and become visible only after successful handoff compaction — a transactional step, so a failed handoff does not quietly lose pages. If a discard cannot be committed after compaction, all pages are retained and the handoff completion reports a warning.

## 6. Delegation and the always-on surfaces

The notebook is shared machinery, not a single-context scratchpad. Every agent start injects an `## Active Notebook Topic` section, including either the topic and its source or a no-topic prompt. When pages exist, every agent start also injects `## Active Notebook Pages` with page names and first-line previews — not page bodies. Spawned children receive shared `notebook_write`, `notebook_read`, and `notebook_index` access, so pages are visible across parent and child contexts, and a child's findings become part of the same work-stream memory. Bodies are fetched by name on demand, which is why the injected listing carries previews.

## Appendix — baseline behaviour rows

<details>
<summary><b>PB-NOTEBOOK-01 … 45 — 45 atomic behaviour rows, evidence at 48b5241</b></summary>

### 1. Page model and writing

| ID | Behaviour | Evidence |
| --- | --- | --- |
| PB-NOTEBOOK-01 | A notebook is a set of agent-named pages, each mapping one name to one Markdown body. | `state.ts:16` |
| PB-NOTEBOOK-02 | Pages are scoped to the active session branch and work stream, rather than providing forever memory. | `docs/architecture.md:52` |
| PB-NOTEBOOK-03 | `notebook_write` requires string `name` and string `content` parameters. | `notebook/tools.ts:19-30` |
| PB-NOTEBOOK-04 | `notebook_write` describes kebab-case names as a preference for stable, subject-oriented identifiers. | `notebook/tools.ts:19-22` |
| PB-NOTEBOOK-05 | Writing an existing page name replaces its whole body, making same-name writes a refinement rather than an append or merge. | `notebook/tools.ts:67-70`; `notebook/store.ts:90-98` |
| PB-NOTEBOOK-06 | Notebook writes are serialized, so competing same-name writes take effect in completion order. | `notebook/tools.ts:65-70`; `notebook/store.ts:24-49` |
| PB-NOTEBOOK-07 | A successful write reports `Saved notebook page "<name>".` and includes the current page list. | `notebook/tools.ts:123-136` |
| PB-NOTEBOOK-08 | The notebook doctrine treats re-derivable code facts as discardable cache material at handoff. | `system-prompt.ts:30-34` |
| PB-NOTEBOOK-09 | The notebook doctrine says to keep and refresh non-recoverable user guidance, learned approaches, design, task scope, and working memory. | `system-prompt.ts:30-35` |

### 2. Reading, indexing, and content limits

| ID | Behaviour | Evidence |
| --- | --- | --- |
| PB-NOTEBOOK-10 | `notebook_read` requires a string page `name`. | `notebook/tools.ts:32-36` |
| PB-NOTEBOOK-11 | Reading an existing page returns its full stored body between `--- <name> ---` delimiters. | `notebook/tools.ts:190-201` |
| PB-NOTEBOOK-12 | Reading a missing page does not throw; it reports `Notebook page "<name>" not found.` and returns the current page list. | `notebook/tools.ts:177-188` |
| PB-NOTEBOOK-13 | `notebook_index` takes no parameters. | `notebook/tools.ts:38`; `notebook/tools.ts:209-249` |
| PB-NOTEBOOK-14 | `notebook_index` lists pages alphabetically as name plus first-line preview, or shows `(empty)`. | `notebook/tools.ts:233-245`; `notebook/store.ts:51-72` |
| PB-NOTEBOOK-15 | A page preview is its first line, capped at 80 characters; longer lines show 77 characters followed by `...`. | `notebook/store.ts:51-60` |
| PB-NOTEBOOK-16 | `notebook_write` head-truncates content at the first of 2,000 lines or 50 KiB, retaining the beginning rather than the tail. | `notebook/tools.ts:25-30`; `notebook/store.ts:5-8`; `notebook/store.ts:81-86` |
| PB-NOTEBOOK-17 | Write truncation is silent: the saved result does not say that content was clipped. | `notebook/store.ts:81-98`; `notebook/tools.ts:123-136` |
| PB-NOTEBOOK-18 | If the first line alone exceeds 50 KiB, the persisted page body is empty and the write still reports success. | `notebook/store.ts:81-98`; `notebook/tools.ts:123-136` |
| PB-NOTEBOOK-19 | No page-count cap or accumulated-page-size warning is exposed. | `notebook/store.ts:51-98`; `index.ts:775-802` |

### 3. Active topic and `/notebook`

| ID | Behaviour | Evidence |
| --- | --- | --- |
| PB-NOTEBOOK-20 | `notebook_topic_set` requires a string `topic` parameter. | `notebook/topic-tool.ts:20-26` |
| PB-NOTEBOOK-21 | A topic is normalized by trimming, lowercasing, replacing non-alphanumeric runs with `-`, trimming edge dashes, and limiting the result to 80 characters. | `notebook/topic.ts:13-20` |
| PB-NOTEBOOK-22 | A topic that normalizes to empty is rejected with `Notebook topic cannot be empty.` | `notebook/topic.ts:22-29` |
| PB-NOTEBOOK-23 | With no active topic, `notebook_topic_set` establishes an agent-sourced topic and reports its normalized value. | `notebook/topic-tool.ts:46-53` |
| PB-NOTEBOOK-24 | Setting the same normalized topic again is a no-op that reports it is already set. | `notebook/topic-tool.ts:38-45` |
| PB-NOTEBOOK-25 | `notebook_topic_set` cannot change an existing topic; it directs the agent to handoff instead. | `notebook/topic-tool.ts:29-37` |
| PB-NOTEBOOK-26 | A human-set topic is authoritative: the agent tool's rejection explicitly says it cannot override it. | `notebook/topic-tool.ts:29-34` |
| PB-NOTEBOOK-27 | `/notebook <topic>` sets a human-sourced topic. | `index.ts:648-655` |
| PB-NOTEBOOK-28 | When `/notebook <topic>` changes an existing topic, the UI warns that it is a likely task boundary and recommends handoff before continuing. | `index.ts:652-661` |
| PB-NOTEBOOK-29 | A successful handoff clears the active topic, requiring the next context to establish a fresh semantic frame. | `handoff/tool.ts:153-166`; `system-prompt.ts:49-52` |
| PB-NOTEBOOK-30 | `/new` clears both notebook pages and the active topic. | `state.ts:216-230` |
| PB-NOTEBOOK-31 | The status bar shows `🧭 <topic>` when set and dim `🧭 -` when no topic is active. | `tui.ts:72-78` |

### 4. Continuity, branch reconstruction, and handoff pruning

| ID | Behaviour | Evidence |
| --- | --- | --- |
| PB-NOTEBOOK-32 | Pages survive handoff and resume within the same work stream because they are stored in session custom entries. | `docs/architecture.md:52`; `notebook/store.ts:90-98` |
| PB-NOTEBOOK-33 | Page content is stored durably with its committed generation, so a resume reconstructs the newest committed version rather than an abandoned one. | `notebook/store.ts:93-98` |
| PB-NOTEBOOK-34 | Committing a generation makes the current page set visible; a newer committed generation supersedes earlier ones. | `notebook/store.ts:126-130`; `notebook/store.ts:147-149` |
| PB-NOTEBOOK-35 | On session start and session-tree navigation, the visible notebook is reconstructed from the active branch. | `notebook/rehydration.ts:1-15`; `notebook/rehydration.ts:126-134`; `index.ts:960-969` |
| PB-NOTEBOOK-36 | Reconstruction scans page entries newest-to-oldest and retains only pages in the committed generation. | `notebook/rehydration.ts:84-107` |
| PB-NOTEBOOK-37 | Handoff accepts optional `discardPages` page names to remove stale pages. | `handoff/tool.ts:302-315` |
| PB-NOTEBOOK-38 | Requested page discards are staged and become visible only after successful handoff compaction. | `notebook/store.ts:107-144`; `handoff/tool.ts:339-360` |
| PB-NOTEBOOK-39 | If a discard cannot be committed after compaction, all pages are retained and the handoff completion reports a warning. | `handoff/tool.ts:233-246` |

### 5. Agent, child, and TUI surfaces

| ID | Behaviour | Evidence |
| --- | --- | --- |
| PB-NOTEBOOK-40 | Every agent start injects an `## Active Notebook Topic` section, including either the topic/source or a no-topic prompt. | `index.ts:752-774` |
| PB-NOTEBOOK-41 | When pages exist, every agent start injects `## Active Notebook Pages` with page names and first-line previews, not page bodies. | `index.ts:775-801` |
| PB-NOTEBOOK-42 | Spawned children receive shared `notebook_write`, `notebook_read`, and `notebook_index` access, so pages are visible across parent and child contexts. | `spawn/index.ts:327-342` |
| PB-NOTEBOOK-43 | `/notebook` without an argument opens a UI page selector when a UI is available. | `index.ts:663-688` |
| PB-NOTEBOOK-44 | Selecting a page in the `/notebook` overlay shows at most its first 500 characters, followed by `...` when clipped. | `index.ts:696-715` |
| PB-NOTEBOOK-45 | The status bar shows `📒 N` pages, or dim `📒 0` when empty so notebook availability remains discoverable. | `tui.ts:49-57` |

</details>
