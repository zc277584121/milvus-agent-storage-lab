# Agent storage experiments

## Goal

Evaluate Milvus as a searchable index over existing harness data and as storage
for reconstructing conversation history in an app or TUI. Start with real harness
logs and small demos. Native harness continuation is a later, adapter-specific
experiment. MemSearch is a potential consumer of this independent project.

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

## Initial experiments

| Experiment | Evidence to collect |
| --- | --- |
| Import harness logs and database exports | Stable IDs, source fidelity, incremental updates |
| Reconstruct a conversation | Ordered messages, tool states, compact boundaries, branches, attachments |
| Grep, JSON-path Grep, filtering, optional BM25 | Match correctness, evidence locations, latency, storage cost |
| Join question retrieval with execution evidence | Matching turns without duplicates or premature top-K filtering |
| Token accounting and writeback | Provider/cache normalization, subagent totals, late usage and evaluation updates |
| Topic clustering and off-topic detection | Labeled examples, user counts, inspectable source evidence |
| Retention and compression | Hot/cold read cost, shared-prefix references, deletion behavior |

Start with Claude Code, Codex, OpenCode, and T3 Code; add trace-platform and
OpenTelemetry adapters. Prefer real harness-generated data, with public datasets
as supplements. Record build/SDK versions, configuration, dataset characteristics,
correctness checks, and performance results. A walkthrough of the adapters can
later become the import tutorial.
