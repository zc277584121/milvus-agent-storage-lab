# Agent storage experiments

This is the schema and scope overview. The detailed experiment notes are
[retrieval and query cases](retrieval-and-query-cases.md),
[source adapters](source-adapters.md), and [storage semantics](storage-semantics.md).

## Goals

Determine what storage agent workloads need and whether current and future Milvus
builds and the public [Agentbase](https://zilliz.com/lp/agentbase) design meet those
needs. Use small, reproducible demos with real open-source harness runs to identify
working capabilities, gaps, and tradeoffs in fidelity, latency, storage, and
integration effort.

This is an independent project that can connect external systems and serve
MemSearch. The three-collection schema below is the starting point for testing
these goals.

| Area | What to validate |
| --- | --- |
| 1. Trajectory model and access | Map session/turn/step data into an ingestible schema, preserve source meaning, and enforce tenant and row-level permissions throughout retrieval and analysis. |
| 2. Retrieval and agent APIs | Let an agent use Grep, full-text search, filtering, and selective semantic retrieval through existing APIs. Test full tool outputs, returned context, and ease of following a hit back to its source. Compare JSON-path Grep and semi joins as builds make them available. |
| 3. Complex content | Ingest PDFs, images, generated artifacts, and long outputs; connect original content, extracted text or descriptions, search hits, and the owning execution. |
| 4. Clio-style analysis | Analyze user discussions, extract attributes, label and cluster topics, inspect representative examples, and aggregate by distinct users. Test privacy thresholds for reporting clusters. |
| 5. Anomaly detection | Find off-topic trajectories relative to a task or topic, with evidence that distinguishes meaningful deviations from normal tool use or subagent work. |
| 6. Operational queries | Query per-question token consumption, cache reads/writes, model roundtrips, and the turns with the most roundtrips. Account for subagents and retain the basis for cost attribution. |
| 7. Update loop | Generate and write back summaries, scores, labels, and other derived results; retrieve them in subsequent queries. Check late updates, repeated jobs, and links to the source version. |
| 8. Lifecycle | Explore forgetting, retention, hot/cold separation, and trajectory compression. Measure savings and retrieval/reconstruction effects, including shared fork history and derived data. |
| 9. Interoperability | Import vendor JSONL, database-backed histories, trace-platform exports, and OpenTelemetry data through small adapters. Preserve native IDs and parent relationships; document how each source maps to session/turn/step. |

## Scope and progression

Start as an index over existing files, databases, and exported traces. This gives
teams and their agents a shared retrieval and analysis layer while keeping source
systems in place. Exported data is also the entry point for connecting established
agent and observability platforms.

Run a complete retrieval-and-analysis loop, including writeback and reuse by an
agent or MemSearch. This tests both storage behavior and how easily agents can
call the APIs and use the returned evidence.

Explore primary trajectory storage separately: write history directly, then reopen
the conversation in an app or TUI with messages, tools, attachments, compaction,
forks, and subagents intact. Native harness continuation is a further,
adapter-specific experiment. Record the fidelity and consistency requirements
that each level adds.

Further experiments from the platform analysis include sequence queries, similar
failure retrieval, and links from memories, evaluations, or rewards back to source
trajectories. Memory extraction and offline consolidation can use MemSearch or
external workers. Keep these as incremental experiments; the first deliverable is
one working loop with a small adapter.

## Granularity

- **Session:** the complete conversation, including its execution history.
- **Turn:** one user request and the work leading to its response.
- **Step:** one agent decision/model iteration, including the tool calls it starts
  and their results. Parallel calls can belong to one step; late results update
  their originating step. A final answer can be a step without tools.
- **Session event:** a harness operation such as creation, fork, compaction, model
  switching, interruption, or approval. Events can reference a turn or step.

Images, PDFs, and URLs are inputs or artifacts. Reading, generating, or visiting
them is an action within a step. Preserve typed content and original source IDs.

## Three collections

Types below use Milvus names. `VARCHAR(n)` means `max_length=n` bytes. `D` is the
embedding dimension selected for the experiment. Primary keys are assigned by the
adapter and remain stable across repeated imports. Nullable fields may be absent;
unknown values stay NULL. Supply `{}` for empty, non-null JSON metadata.

All three collections have these fields:

| Field | Milvus type | Nullable | Meaning |
| --- | --- | --- | --- |
| `tenant_id` | `VARCHAR(128)` | No | Tenant boundary |
| `scope_id` | `VARCHAR(128)` | No | Authorized project or team scope |
| `session_id` | `VARCHAR(128)` | No | Session that owns this record |
| `metadata` | `JSON` | No | Source format/version, native IDs, and extensions |

The service enforces tenant and scope filters on every read, including inherited
history. These columns alone do not implement row-level authorization.

### `turns`

One row per turn. Questions and answers are searchable projections of the retained
typed content; preserve original user messages, attachment references, and their
order in `metadata.inputs`. Keep answer step references in `metadata.answer_steps`.

| Field | Milvus type | Nullable | Meaning |
| --- | --- | --- | --- |
| `turn_id` | `VARCHAR(128)` | No | Primary key |
| `user_id` | `VARCHAR(128)` | Yes | Requesting user |
| `turn_no` | `INT64` | No | Logical turn position in the session, starting at 1 |
| `question` | `TEXT` | Yes | User input text |
| `answer` | `TEXT` | Yes | Final user-facing answer text |
| `started_at` | `TIMESTAMPTZ` | Yes | Turn start |
| `ended_at` | `TIMESTAMPTZ` | Yes | Turn end |
| `input_tokens` | `INT64` | Yes | Total input, including cache reads and writes |
| `output_tokens` | `INT64` | Yes | Total output |
| `cache_read_tokens` | `INT64` | Yes | Cached input read |
| `cache_write_tokens` | `INT64` | Yes | Input written to cache |
| `model_calls` | `INT64` | Yes | Distinct actual model requests |
| `question_embedding` | `FLOAT_VECTOR(dim=D)` | Yes | Question retrieval and topic analysis |
| `answer_embedding` | `FLOAT_VECTOR(dim=D)` | Yes | Answer and solution retrieval |

Keep status in `metadata.status`. Summary generation and named evaluations are
optional metadata. Normalize provider usage before aggregation, retain original
usage on the owning step/event, and deduplicate requests across streams and
parent/child totals. Cache counts are subsets of total input, not extra tokens.

### `steps`

One row per step. `payload` retains ordered, typed messages, tool calls and results,
artifact references, native fields, and usage. Retain call IDs and completion state
so a step can be reconstructed while tools are pending or after interruption.

| Field | Milvus type | Nullable | Meaning |
| --- | --- | --- | --- |
| `step_id` | `VARCHAR(128)` | No | Primary key |
| `turn_id` | `VARCHAR(128)` | No | Owning turn |
| `agent_id` | `VARCHAR(128)` | No | Agent execution stream |
| `parent_step_id` | `VARCHAR(128)` | Yes | Step that delegated this child work |
| `seq` | `INT64` | No | Start position in the agent's session timeline |
| `status` | `VARCHAR(32)` | No | Execution state |
| `started_at` | `TIMESTAMPTZ` | Yes | Step start |
| `ended_at` | `TIMESTAMPTZ` | Yes | Step end |
| `payload` | `JSON` | No | Full structured step content |

### `session_events`

One row per harness operation. Creation/update events carry session metadata so
the initial design can reconstruct session state without a separate session table.

| Field | Milvus type | Nullable | Meaning |
| --- | --- | --- | --- |
| `event_id` | `VARCHAR(128)` | No | Primary key |
| `agent_id` | `VARCHAR(128)` | No | Affected stream; use the main stream for session operations |
| `turn_id` | `VARCHAR(128)` | Yes | Related turn |
| `step_id` | `VARCHAR(128)` | Yes | Related step |
| `seq` | `INT64` | No | Position in the same timeline used by steps |
| `kind` | `VARCHAR(64)` | No | Operation type |
| `timestamp` | `TIMESTAMPTZ` | Yes | Source event time |
| `payload` | `JSON` | No | Operation details and optional usage |

Within each `(session_id, agent_id)` stream, the adapter assigns a common order to
inputs, step content, and control events. Preserve internal content positions;
step start order alone cannot reconstruct interleaved activity. Parallel streams
retain causal links rather than inventing a global execution order.

## Forks and subagents

A fork creates a new session referencing a fixed source revision and cutoff.
Completed turns and steps in the prefix remain shared; only new branch work is
written. The history reader resolves ancestors and combines the selected prefix
with branch-local records. Filtering by the new `session_id` alone returns only
new work. Forking within a turn creates a branch-specific turn projection while
sharing its earlier steps. Referenced content must remain version-stable and live
while a branch depends on it. Retention must account for these references.

Subagent steps use the originating session/turn, a distinct `agent_id`, and the
delegating `parent_step_id`. Preserve native child-session IDs in metadata. Store
the actual delegated input or fixed context references, without copying all parent
steps. Count each actual model request once; inherited history is not new usage.

## Content and version capabilities

Use JSON payloads as the initial structured representation and preserve full text.
Keep attachment bytes in persistent file/object storage with stable references.
Measure payload sizes, write/update cost, and partial-read behavior on real data.

Check the exact Milvus build and configuration. At the inspected master revision
[`de55f77b`](https://github.com/milvus-io/milvus/blob/de55f77b01f35668c4b4675e9fab05543b5d7bc2/pkg/util/paramtable/component_param.go):

- `common.JSONMaxLength` defaults to 64 KiB and is configurable.
- `common.enableCollectionWithoutVector` defaults to true. Steps and session events
  need no vector fields on builds supporting scalar-only collections.

Verify JSON-path Grep and semi joins independently. For builds whose Grep accepts
only `TEXT`/`VARCHAR`, an experiment may add a derived `search_text: TEXT` field and
retain source-path/offset mappings. Compare matches against original string values;
preserve full output rather than truncating it to fit a retrieval projection.
For join experiments, verify evidence-to-turn mappings, deduplication, and
filtering before top-K selection.

The [retrieval notes](retrieval-and-query-cases.md) specify JSON string-leaf
matching, evidence coordinates, Grep-to-semi-join composition, and 22 query cases.
The [adapter notes](source-adapters.md) describe source-specific API versions,
identity mapping, content coverage, and incremental synchronization.

## First end-to-end experiment

1. Run a real task in one open-source harness and ingest the resulting history.
   Verify source IDs, ordering, tool outputs, and repeated-import behavior.
2. Have an agent query that history using Grep and filters, inspect the matching
   evidence, and answer token-usage and roundtrip questions. Add full-text and
   semantic retrieval comparisons where useful.
3. Derive a summary, topic label, or evaluation, write it back with source
   references, and retrieve it during a subsequent agent task.
4. Compare the stored history with the original conversation and check access
   isolation across tenants and scopes. Add fork, compact, subagent, and
   multimodal cases incrementally.

Use the wider goal list to add corpus-level clustering, off-topic detection,
database/trace adapters, lifecycle experiments, and reconstruction tests.

## Data and deliverables

Prefer real harness-generated logs; supplement with public datasets when needed.
Candidate adapters include Claude Code, Codex, OpenCode, T3 Code, trace platforms,
and OpenTelemetry. Compare their granularity, relationships, update behavior,
branch handling, content fidelity, and adapter complexity.

Publish runnable demos and a capability matrix tied to exact Milvus/SDK versions,
configuration, and dataset characteristics. Report correctness, agent API call
success, latency, storage/index size, and write/update cost. Measure nullable
embeddings and optional BM25 against the Grep-only baseline. Record remaining
Agentbase design gaps and the smallest changes needed to address them.

Produce a tutorial that imports coding-agent histories into Agentbase and compares
the source formats' strengths and weaknesses. Include database-backed histories
alongside JSONL as their adapters become available.
