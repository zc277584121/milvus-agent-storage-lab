# Source adapters and tracing-platform differences

The project ingests existing data through small adapters. A source-native archive
retains what was received; the [three collections](design.md#three-collections)
are the queryable projection. Start with exported files and bounded API reads,
then add incremental synchronization where it is useful.

Public documentation checked: 2026-12-07. The routes below are researched entry
points; connector implementations and account-level access tests are pending.
Pin the provider/API version and export options in every fixture manifest.

## Grain comes before field mapping

Our session is a conversation; a turn is a user request and its response-producing
work; a step is an agent decision/model iteration with associated tools. A tracing
span is usually one instrumented operation, which can be a model call, tool call,
retrieval, or a wrapper around many operations. Several spans can map to one step.

```text
Conversation/session
  User turn
    Root request trace / invocation
      Agent or chain wrapper
        Model-call span       -> step A
        Tool-call span        -> step A, linked by call ID
        Model-call span       -> step B
      Nested agent invocation -> another agent_id, linked to delegating step
```

This diagram is a mapping example. Some sources put several turns in one trace,
or split one turn across traces. A parent span establishes instrumentation
ancestry, not necessarily tool ownership or the next agent step. Use explicit
request/turn IDs, tool-call IDs, and harness metadata to establish those relations.

| Source concept | Canonical treatment |
| --- | --- |
| Conversation/thread identifier | Candidate `session_id`, namespaced by source deployment/project. |
| Root request with a known user-turn boundary | `turns` row; record the boundary evidence in metadata. |
| Actual agent decision/model invocation | `steps` row, with provider/native IDs and typed content. |
| Tool span | Associated tool input/output in the originating step when the link is known. |
| Wrapper/chain span | Preserve in source metadata/archive; do not count it as another model request. |
| Compact/fork/approval/interrupt operation | `session_events` row when explicitly present. |
| Feedback/evaluation/signal | Derived metadata attached to its actual subject and source revision. |
| Missing or ambiguous boundary | Retain the raw record and mapping diagnostic; defer that canonical projection until an adapter can establish the relationship. |

An import report must distinguish received records, mapped records, pending
relationships, omitted content, and source truncation/sampling. Trace-only data
can support native trace inspection even when it cannot reconstruct a complete
conversation. Keep unknown content unknown; an absent output is not an empty
successful answer. A vendor's broad `event` concept does not imply that its rows
belong in our harness-control `session_events` collection.

## Platform comparison

The mapping column is our adapter proposal. Linked documents describe the source
model and read/export mechanisms.

| Platform | Native grain and relationships | First ingestion route | Mapping and main checks |
| --- | --- | --- | --- |
| LangSmith | Runs/spans form traces through `trace_id` and `parent_run_id`; thread metadata groups conversation traces. | Runs Query API; Parquet bulk export for larger archives. [Run format][ls-model], [threads][ls-threads], [query][ls-query]. | Thread -> session; known root request -> turn; LLM run plus associated tool runs -> step. Distinguish the environment's top-level `session_id` from conversation metadata. |
| Langfuse | Observations have `traceId`, `parentObservationId`, type, and optional `sessionId`; scores have their own subjects. | Observations API v2 plus Scores API v3; a JSON download is a small fixture route. [API][lf-api], [downloads][lf-download]. | Group by session and request; keep generation/tool relationships and score targets. Explicitly request I/O and metadata. |
| Braintrust | Log rows carry `id`, `span_id`, `root_span_id`, `span_parents`, I/O, metrics, and scores. | SQL/BTQL query API or span exports to JSONL/Parquet. [Format][bt-model], [query][bt-sql], [cloud export][bt-export]. | Import span-shaped rows, preserve all parent links and revisions; derive turns only from request/conversation evidence. Trace-summary exports serve aggregate analysis. |
| Arize Phoenix | OpenTelemetry traces with OpenInference operation/content attributes; session context groups related work. | Phoenix span query/export API or OTLP JSON export. [Export][px-export], [download formats][px-download], [conventions][oi]. | Reuse an OTLP reader plus OpenInference mapping; retain trace/span/parent IDs, typed attributes, and separately fetched annotations. |
| Arize AX | Trace/span/session model with OpenInference attributes; its export clients differ from Phoenix. | `ax traces export` for complete selected traces, or AX REST/Arrow Flight for bulk reads. [Vendor export guide][ax-export]. | Reuse semantic mapping with a separate transport adapter. Check whether an export contains all spans of selected traces or just matching spans. |
| Datadog Agent/LLM Observability | Traces contain typed agent/workflow/LLM/tool/retrieval spans with parent IDs and metrics. | LLM Observability Export API, with explicit time bounds and pagination. [Export API][dd-export]. | Preserve site, app, trace/span IDs, I/O and evaluations; resolve conversation identity from available tags/metadata. |
| Raindrop | Logged interaction events grouped into conversations, associated with traces and signals. An event can represent a user turn, response, or tool call. | Query API event reads plus relevant signal/trace detail. [Events][rd-events], [Query SDK][rd-query]. | Conversation -> session; classify each event before mapping. Fetch tool/trace detail when available; carry signal provenance separately. |
| OpenTelemetry / OpenInference | OTLP supplies traces, spans, links, events, resources, and instrumentation scope. GenAI/OpenInference attributes add AI meaning. | Receive a collector export or consume OTLP files; apply a versioned convention mapper. [OTel GenAI][otel-agent], [OpenInference][oi]. | Preserve the transport envelope and convention version. Link conversation, request, agent, tool, and content using available attributes. |

## Provider-specific adapter notes

### LangSmith

The current query guide recommends `runs.query` / `POST /api/v2/runs/query` and
deprecates `list_runs` and `read_run`. Explicit field selection and a time range
are essential: the documented defaults return IDs and a limited lookback. Use the
version-matched query API, fetch the complete selected trace trees, and retain
streaming events. [Query guide][ls-query].

The run's top-level `session_id` identifies its tracing environment or experiment.
Conversation identity comes from metadata such as `thread_id` or `session_id`.
Keep both namespaces. `dotted_order` and parent IDs are useful source ordering
evidence, while user-turn boundaries still come from the instrumented request.
[Run format][ls-model], [thread grouping][ls-threads].

For fixtures, select a bounded set of traces and include inputs, outputs, events,
metadata, usage, and feedback. For bulk import, consume the provider's Parquet
export and manifest; verify account eligibility and the chosen export format.
[Bulk export][ls-bulk].

### Langfuse

Read `/api/public/v2/observations` with at least
`fields=core,basic,time,io,metadata,model,usage,trace_context`, follow `meta.cursor`,
and retain `parentObservationId`. The API defaults omit I/O; returned I/O can be
raw strings. Preserve the raw value before any documented decoding. Request full
metadata values where the endpoint otherwise truncates them. [Public API][lf-api].

Read scores through `/api/public/v3/scores`, including their subject information.
A score can target an observation, trace, session, or experiment, so keep that
target when projecting evaluations. Use updated timestamps and overlapping reads
to reconcile late data. [Public API][lf-api].

UI downloads can omit very large I/O. Compare fixture content with the API and
record missing fields. A session download and a complete observation export are
different input shapes. [Download behavior][lf-download].

### Braintrust

Use span-shaped `project_logs` queries via `POST /btql`, or cloud exports configured
for spans. Preserve `id` separately from `span_id`, along with `root_span_id` and
`span_parents`. Scores, metrics, and expected outputs belong to the original
subject. [Span format][bt-model], [query/export API][bt-api-export].

Cloud export distinguishes trace summaries from individual spans. Exported rows
are ordered by `_xact_id`, which is a write sequence, not execution order; rows
committed together can share it. Rewound exports can repeat records in new files.
Use source row identity and revision for reconciliation, and rebuild execution
relationships from IDs. [Cloud export][bt-export].

Test a late score, an updated output, and a replayed export batch. Preserve the
latest source state while retaining archived revisions needed by analyses or
forks. Do not infer an agent roundtrip from each exported row revision.

### Phoenix and Arize AX

Phoenix offers span queries/dataframes and downloadable OTLP JSON or native JSONL.
Choose OTLP for preserving the transport envelope; choose the SDK query route for
a small filtered fixture. Fetch annotations as a separate resource when they are
not included. [Queries][px-export], [downloads][px-download].

AX's vendor guide distinguishes exporting matching spans from exporting complete
traces and describes REST and Arrow Flight paths. Use the complete-trace route
for reconstruction fixtures. Record the space/project, time window, and export
transport. [AX guide][ax-export].

Both adapters can share OpenInference decoding, including indexed message
attributes, operation kinds, and token counts. Keep source-native attributes and
content references alongside the normalized values. Evaluate whether flattening
and reassembly preserve message order, tool-call IDs, and multimodal parts.
[OpenInference specification][oi].

### Datadog

Use `POST /api/v2/llm-obs/v1/spans/events/search` on the appropriate site, with API
and application keys, explicit `from`/`to`, and cursor pagination. The documented
default window is 15 minutes. Fetch enough fields to retain parent links, typed
I/O, metrics, and evaluations. [Export API][dd-export].

The export option `include_attachments` controls retrieval of truncated I/O, and
responses have a documented size limit. Check it with a large-output fixture and
smaller pages. Normalize nanosecond timestamps while retaining originals. Treat
the returned data envelope and pagination cursor separately from the span record.
[Export API][dd-export].

### Raindrop

Read events using `GET /v1/events` or the Query SDK, with a Query API key and an
explicit project. The read key differs from the ingestion key. Preserve event,
conversation, user, and project IDs; page through signals and associate them with
their affected events. [Query SDK][rd-query], [API reference][rd-api].

An event is the product's logged interaction and may be coarser or finer than a
turn. Read the available trace detail before constructing steps. If an export
contains only an interaction's input/output, report turn-level coverage and leave
the missing execution history unclaimed. [Event model][rd-events].

### OpenTelemetry and OpenInference

OTLP is a transport/data model. GenAI and OpenInference are semantic mappings on
top of it. Record `schema_url`, instrumentation scope/version, resource attributes,
and the original convention namespace. Decode them through separate mappings
before applying provider-specific aliases. [OpenInference][oi].

The inspected GenAI agent convention defines `gen_ai.conversation.id` when the
instrumentation actually has a conversation ID. Keep it as source evidence;
never manufacture it from a trace ID. The conventions are marked Development, so
pin a revision. [Agent spans][otel-agent].

Model instructions and content are opt-in in the inspected convention and may
arrive on spans, events, or external references. Check what was captured, sampled,
truncated, or redacted before claiming Grep or reconstruction coverage. Register
both span and associated event/log inputs when the producer uses them.
[Content capture][otel-model].

A collector fan-out is a prospective ingestion route. Historical records already
inside a platform still require its read/export API. Platform-added scores,
annotations, and issues need separate synchronization even when live spans use a
shared OTLP pipeline.

## Harness files and databases

Use the same projection contract for file and database adapters. Their difference
is how records and changes are discovered.

| Source shape | Initial read | Incremental read and fidelity checks |
| --- | --- | --- |
| Claude Code / Codex JSONL histories | Parse source-versioned records and retain file/session/native IDs. | Track file identity and byte offset; handle a partial final line, rotation, rewrites, compact records, and child-agent histories. A JSONL line is a source record, not automatically a step. |
| OpenCode database-backed history | Read a consistent export/snapshot of session, message, and message-part entities. | Reconcile mutable parts and completion/usage updates with IDs and change markers; preserve parent/fork relationships from the source schema. |
| T3 Code database/event-backed history | Import exported events and/or conversation projections from a pinned version. | Identify the authoritative stream and projection watermark; use one copy for canonical content and the other for verification. |
| Trace-platform database snapshots | Prefer supported exports/API reads first; use a snapshot adapter when a concrete deployment requires it. | Pin schema/version and transaction boundary; internal tables can contain ingestion/projection state beyond the logical trace model. |

Before implementing each database adapter, record its actual schema and keys in
the fixture manifest. The reusable ideas are small content parts, stable parent
IDs, immutable event history where present, and read projections. Our collection
count follows the target query workload rather than the source's table count.

## Minimal adapter contract

An adapter needs four operations: read a bounded batch, retain the source envelope,
normalize records with known relationships, and checkpoint after durable writes.
Use one shared writer for the three collections and one shared artifact resolver.
Provider code handles transport, field mapping, and change detection.

Record this source information in metadata or the import manifest:

| Information | Purpose |
| --- | --- |
| Source type, deployment/project, format/API and adapter version | Reproduce decoding and separate identity namespaces. |
| Native conversation/request/trace/span/message/call IDs and all parent/link IDs | Preserve relations and deduplicate repeated exports. |
| Source update sequence/time, content hash, batch ID, and raw record location | Reconcile changes and recover source versions. |
| Boundary evidence and content/usage completeness | Make mapped grain and query coverage inspectable. |
| Provider model, raw usage, units, and sampling/content-capture settings | Normalize costs and distinguish missing data from zero. |
| Attachment identity, content hash, media type, and retrieval state | Rehydrate multimodal or external content. |

Derive canonical IDs from the source instance, source project, entity type, and
native identity. Do not collapse identical text from different requests. When
several platforms contain the same execution, correlate explicit original
request/span IDs; record uncertain cross-source matches rather than summing them.

Resolve local tenant/scope authorization from the configured source connection.
Source user IDs and tags describe the data; they do not grant access. Artifact
fetches and derived-result reads use the same local authorization rules.

The initial access model grants whole scopes. For private conversations within a
project, assign narrower scopes or add an explicit owner/share predicate derived
from trusted connection policy. Carry that restriction into steps, events, fork
resolution, and derived data. Test two users in the same tenant as well as two
different tenants; local project membership alone need not grant every row.

### Incremental import

Snapshot a bounded window first. Then use an update cursor where available, or
overlapping windows and ID/hash reconciliation. Keep a pending set for unfinished
operations and missing parents. Revisit it when later records or scores arrive.

Creation time and increasing execution sequence alone miss updates to old rows.
Advance a checkpoint only after the batch is durable, tolerate replay, and record
deletion/tombstone behavior. Start with immutable fixture snapshots for correctness
tests; separately test concurrent reads and source mutations.

Use these adapter acceptance cases: replayed batch, late child span, late score,
missing root, two conversations sharing a project, one turn crossing traces,
tool-call IDs differing from span IDs, Unicode/large I/O, missing attachments,
sampling, and a source record updated after the ingestion watermark.

## Rollout

Begin with one real harness file adapter and one tracing export adapter, preferably
a local Phoenix fixture or a Langfuse export with full observations. Complete
normalization, Grep, usage accounting, and one writeback/retrieval loop. Then add a
database-backed harness and the remaining platform transports using the same
acceptance cases. This gives each new connector a small, reviewable scope.

[ls-model]: https://docs.langchain.com/langsmith/run-data-format
[ls-threads]: https://docs.langchain.com/langsmith/threads
[ls-query]: https://docs.langchain.com/langsmith/export-traces
[ls-bulk]: https://docs.langchain.com/langsmith/data-export
[lf-api]: https://langfuse.com/docs/api-and-data-platform/features/public-api
[lf-download]: https://langfuse.com/faq/all/export-single-trace-or-session
[bt-model]: https://docs.braintrust.dev/instrument/advanced-tracing
[bt-sql]: https://docs.braintrust.dev/reference/sql
[bt-api-export]: https://docs.braintrust.dev/annotate/export
[bt-export]: https://docs.braintrust.dev/admin/data-management/export
[px-export]: https://arize.com/docs/phoenix/tracing/how-to-tracing/importing-and-exporting-traces/extract-data-from-spans
[px-download]: https://github.com/Arize-ai/phoenix/blob/7034495fd56124836d9b143a23189e4fcdc4be6b/docs/phoenix/release-notes/07-2026/07-28-2026-experiment-charts-span-downloads-and-root-span-filters.mdx
[ax-export]: https://github.com/arize-ai/arize-skills/blob/main/skills/arize-trace/SKILL.md
[dd-export]: https://docs.datadoghq.com/llm_observability/investigate/export_api/
[rd-events]: https://www.raindrop.ai/docs/platform/events/
[rd-query]: https://www.raindrop.ai/docs/query-api/sdk/
[rd-api]: https://www.raindrop.ai/docs/query-api/api-reference/
[oi]: https://github.com/Arize-ai/openinference/tree/main/spec
[otel-agent]: https://github.com/open-telemetry/semantic-conventions-genai/blob/f6929856c11c99f2c39fd66456cecc3251ac5f44/docs/gen-ai/gen-ai-agent-spans.md
[otel-model]: https://github.com/open-telemetry/semantic-conventions-genai/blob/f6929856c11c99f2c39fd66456cecc3251ac5f44/docs/gen-ai/gen-ai-spans.md
