# Notebook — Short-Lived Shared Memory

> **Part of the [Product Book](Product-Book).** Baseline of observable product behaviour at `pi-schematic` @ `48b5241` (`main`, 2026-09-28). Rows are atomic; IDs are stable (`PB-NOTEBOOK-<nn>` — never renumber or reuse).

The notebook is agent-curated, short-lived shared memory for one work stream: it carries compact pages through delegation and handoff, rather than becoming a cross-project archive. For the implementation-level, code-cited inventory, see [`docs/notebook.md`](https://github.com/chunkhound/pi-schematic/blob/docs/notebook-product-book/docs/notebook.md).

## 1. Page model and writing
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

## 2. Reading, indexing, and content limits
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

## 3. Active topic and `/notebook`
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

## 4. Continuity, branch reconstruction, and handoff pruning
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

## 5. Agent, child, and TUI surfaces
| ID | Behaviour | Evidence |
| --- | --- | --- |
| PB-NOTEBOOK-40 | Every agent start injects an `## Active Notebook Topic` section, including either the topic/source or a no-topic prompt. | `index.ts:752-774` |
| PB-NOTEBOOK-41 | When pages exist, every agent start injects `## Active Notebook Pages` with page names and first-line previews, not page bodies. | `index.ts:775-801` |
| PB-NOTEBOOK-42 | Spawned children receive shared `notebook_write`, `notebook_read`, and `notebook_index` access, so pages are visible across parent and child contexts. | `spawn/index.ts:327-342` |
| PB-NOTEBOOK-43 | `/notebook` without an argument opens a UI page selector when a UI is available. | `index.ts:663-688` |
| PB-NOTEBOOK-44 | Selecting a page in the `/notebook` overlay shows at most its first 500 characters, followed by `...` when clipped. | `index.ts:696-715` |
| PB-NOTEBOOK-45 | The status bar shows `📒 N` pages, or dim `📒 0` when empty so notebook availability remains discoverable. | `tui.ts:49-57` |

## Limits, edge cases, and failure modes

The write cap is documented only as `Truncated at 50KB / 2000 lines.` in the tool parameter description; the result itself remains a success. The 80-character preview and `/notebook`'s 500-character body view are display limits, not evidence that the stored page is complete. A stale or reset child attempting notebook access receives `Spawn invalidated by reset.` (`notebook/tools.ts:57-63`).

## Known gaps / open questions (not baseline rows)

- **Gap — silent clipping:** a capped write can report success without revealing that its tail was dropped.
- **Gap — empty success:** an oversized first line can create an empty page while reporting success.
- **Gap — ambiguous previews:** clipped content and complete content cannot be distinguished from the 80-character preview.
