# Retrieval capabilities and query cases

This document turns the [storage design](design.md) into experiments. The plans
below describe intended semantics; they are not executable Milvus SQL or SDK
signatures. Each demo must publish the actual requests accepted by its tested build.

## Capability boundaries

Public references were checked on 2026-12-07. No cluster benchmark has run yet.

| Capability | Public baseline and experiment |
| --- | --- |
| Native Grep | The [Grep implementation document][grep] describes matching independent `VARCHAR`/`TEXT` values, LF-oriented lines, context, and UTF-8 byte spans. Exercise this operator directly. |
| Grep over JSON | A separate target: select string values inside `steps.payload`, preserve their paths, and return matching evidence. Test explicit paths, arrays, and recursive traversal separately. |
| Semi join | The [vector-anchored join draft][join] proposes filtering vector candidates using keys from a scalar collection. Compare that plan with an application-side key-set baseline. |
| Grep feeding a semi join | Test composition explicitly: can Grep's selected step rows supply `turn_id` values to the vector pre-filter? Having both APIs independently does not establish this path. |
| Full-text/BM25 | An optional ranked lexical baseline. Measure its benefit for natural-language discovery and its index/write cost. |
| Scalar aggregation and sequence queries | Probe these separately. Use a local compute baseline for unsupported aggregates, ordering, window functions, and multi-table operations. |

The referenced Grep path excludes aggregation, `ORDER BY`, and query iterators;
its line-count mode counts matching lines inside a value. The join draft covers
vector-anchored operations rather than arbitrary scalar joins. Treat these as
constraints of the referenced designs and recheck the exact build. [Grep][grep],
[join proposal][join].

## JSON Grep: preserve structure and full evidence

Consider this illustrative step payload. The shell output is one example of a
tool result; browser, retrieval, database, and image tools retain their own typed
input/output objects in the same `tools` array.

```json
{
  "messages": [{"role": "assistant", "text": "Run the regression tests.", "seq": 4}],
  "tools": [
    {
      "call_id": "call-1",
      "name": "shell",
      "input": {"command": "uv run pytest"},
      "output": {"stdout": "collecting tests\nFAILED test_cache.py::test_expiry\n", "stderr": "", "exit_code": 1},
      "start_seq": 5,
      "end_seq": 7
    }
  ]
}
```

The proposed query searches `payload.tools[*].output.stdout` for `FAILED`, scoped
to an authorized tenant/project and time window. Its evidence should identify:

```json
{
  "session_id": "session-1",
  "turn_id": "turn-1",
  "step_id": "step-2",
  "source_revision": "revision-3",
  "json_pointer": "/tools/0/output/stdout",
  "call_id": "call-1",
  "line_number": 2,
  "byte_start": 17,
  "byte_end": 23,
  "match": "FAILED",
  "coverage": "complete"
}
```

These are proposed adapter output fields, not the current native Grep response.
Offsets are zero-based UTF-8 bytes into the decoded string value, with an exclusive
end; line numbers start at one. The pointer is relative to `payload`. Preserve
the mapping to the original source record as well.

Test four distinct forms of JSON search:

1. A fixed string path, such as one compact summary.
2. An array path, such as every tool output, returning the matching array index.
3. A predicate and match on the same array element: the `shell` tool whose own
   output contains `FAILED`. A different tool's output must not satisfy it.
4. Recursive string-leaf search over a selected subtree. Define whether keys,
   numeric values, and encoded nested JSON are excluded or explicitly decoded.

Search decoded values independently. Serializing the whole JSON changes newlines,
escaping, field boundaries, and match locations. Keep source snapshots outside
the canonical search paths so duplicated native content does not inflate hits.

### Baseline for builds with top-level Grep

An optional `search_text: TEXT` projection can hold the full selected text leaves,
with a path/range map in metadata. Recheck each hit against its original leaf and
map context back to that leaf. Record which paths the projection covers and its
extra storage/update cost. This is an experiment-specific field, not a new
content-fragment table or a replacement for `payload`.

Use full outputs, including a match near the end of a large result. If a value
exceeds a tested storage limit, retain it externally and search it through an
explicit fallback, or report incomplete engine search coverage. A URL alone does
not make external bytes searchable by Milvus. Test oversized single lines,
Unicode, escaped newlines, and patterns at any proposed split boundary before
adopting chunking. See [content preservation](storage-semantics.md#large-content-and-artifacts).

### Schema effect

Successful JSON Grep can remove the duplicated `search_text` projection while
keeping one row per step and typed tool data. Keep frequently filtered routing
fields (`tenant_id`, `scope_id`, `session_id`, `turn_id`, `agent_id`) as columns.
Measure JSON access and index costs before moving more fields into JSON.

## Semi join: connect execution evidence to relevant questions

Example request: "Find five questions similar to this cache-expiry issue, where
a test command failed with `TimeoutError`, and show the relevant output."

```text
Authorized steps
  -> same-tool predicate + Grep("TimeoutError")
  -> distinct (tenant_id, scope_id, turn_id)
  -> restrict authorized turns BEFORE question-vector top-K
  -> fetch matching step evidence for the selected turns
```

Here `turns` is the vector side and `steps` is the evidence side. A semi join
returns each qualifying turn once, even if ten steps match. Evidence expansion is
a subsequent fetch, or a separate supported enrichment operation. Use the
question embedding for similar requests and the answer embedding for similar
solutions; choose the ranking target explicitly.

The application-side baseline first enumerates qualifying keys, then performs
filtered vector search. For very large key sets, use bounded batches and merge
results under the same metric, recording transfer size and approximation effects.
The native candidate is a server-side key-set pre-filter. Both paths must enforce
authorization on both collections.

Searching the global top five and then dropping turns without matching steps can
miss all five qualifying answers. Build an adversarial fixture where relevant
qualifying turns lie below that initial cutoff. Compare against exhaustive scoring
on a small immutable dataset to separate query-plan errors from ANN recall loss.

Other required checks:

- Exhaust all relevant Grep pages or bounded source partitions before treating a
  key set as complete. A first page of step hits is not the candidate universe.
- Deduplicate by turn and preserve all matching evidence IDs separately.
- Keep join IDs globally namespaced; still apply tenant/scope filters on both sides.
- A compact-event condition plus a tool-result condition needs two key sets or a
  supported multi-stage plan. Record this separately from a single-side semi join.
- Compare results on frozen data first, then test concurrent ingestion and updates.
  Record the ingestion watermark and cross-collection consistency actually used.
- Resolve fork membership before session-scoped queries; inherited steps retain
  their original owning session and turn IDs.

### Schema effect

Semi joins let mutable step attributes remain in `steps`, without copying every
tool name, error, or evaluation into the turn's vector row. The existing `turn_id`
is the relationship key. Start with the three collections. A separate derived
memory/evaluation collection becomes an option only if measured write frequency,
multiple embeddings, or lineage requirements justify it.

## Query catalog

`T`, `S`, and `E` below mean `turns`, `steps`, and `session_events`. Every query is
scoped by the authenticated tenant and authorized scopes. "Compute" means an
application/analysis worker baseline, with any native equivalent tested separately.

| ID | User question | Data and plan | Correctness check |
| --- | --- | --- | --- |
| Q01 | Where did this exact error or filename occur? | Grep selected `S.payload` text paths; return step, path, line, and context. | Include late-output hits and distinguish repeated occurrences from matching steps. |
| Q02 | Which shell calls failed with this error? | Same-tool name/status predicate plus JSON Grep. | A matching error from another tool in the same step does not qualify. |
| Q03 | Find similar questions whose execution hit this error. | `S -> T` semi pre-filter, then question ANN; expand evidence. | Correct filtered top-K; one result per turn. |
| Q04 | Find successful solutions similar to this answer, using a PDF. | Artifact predicate on `S`, success/evaluation on `T`, answer ANN. | Known success evidence; artifact belongs to the selected execution. |
| Q05 | Find steps mentioning either spelling of a symbol, with context. | Literal/regex Grep modes over authorized values. | Explicit case/regex semantics and stable source-relative offsets. |
| Q06 | Which turns had a compaction event and a later tool failure? | `E` compact keys, `S` failure keys, stream ordering in compute. | Both conditions apply to the same branch and appropriate execution interval. |
| Q07 | What did this question cost? | `T` usage plus distinct model-request usage in `S` and relevant `E`. | Cache subsets, retries, subagents, unknown usage, and compaction attribution are explicit. |
| Q08 | Which questions required the most model roundtrips? | Rank `T.model_calls`; verify against request IDs. | Model requests are counted; tool results, polling, and streamed fragments are not extra calls. |
| Q09 | Which tool or model caused the most retries or latency? | Typed `S.payload` usage/timing; group in compute. | Wrapper spans and child spans do not double-count; parallel latency is not a duration sum. |
| Q10 | Did the agent call A, then B within 30 seconds? | Ordered tool executions from `S`; sequence matcher in compute. | Distinguish direct parent, eventual descendant, and chronological successor. |
| Q11 | What topics do different users discuss? | Eligible user questions in `T`; embeddings, facets, clustering, distinct-user aggregation. | Deduplicate inherited/imported history; report cluster samples and user thresholds. |
| Q12 | Which trajectories went off-topic? | Compare task intent with selected `S` evidence and topic/embedding features. | Evaluate reviewed examples; useful intermediate tool work is a negative example. |
| Q13 | Find similar failures to this incident. | Failure-filtered `T` retrieval plus `S` evidence; optional selected evidence embeddings. | Similar task wording and similar failure signatures are measured separately. |
| Q14 | Show the summary and its source steps. | Read derived metadata, producer version, and evidence references. | Stale results are identifiable after source changes. |
| Q15 | Re-score failed turns and find those that improved. | Versioned evaluation writeback; compare named evaluations in compute. | Same rubric/source revision or an explicit changed-rubric comparison. |
| Q16 | Reopen the conversation at a compact boundary. | Assemble `T`, ordered `S`, and `E`; load referenced artifacts. | Original visible history and the model's compacted context are distinct views. |
| Q17 | Compare a fork with its parent. | Resolve the shared prefix, then compare branch-local `T`/`S`/`E`. | Shared history appears once; parent edits do not rewrite the branch's past. |
| Q18 | What did the subagent do and how much did it cost? | Filter by execution `agent_id`, follow `parent_step_id`, aggregate request usage. | Delegated input and child output are traceable; parent totals are not added twice. |
| Q19 | Which page or image supports this answer? | Artifact extraction/description in `S`, answer links in `T`, artifact read. | Return page/region and extraction provenance; describe what was actually indexed. |
| Q20 | Can an unauthorized user infer this private trajectory? | Repeat retrieval, joins, counts, clustering, and evidence reads across tenants and across permissions within one tenant. | No row, snippet, aggregate, or artifact leaks through a secondary fetch. |
| Q21 | Can old trajectories move to cold storage and still be found? | Policy-selected cold payloads, retained hot projections, rehydration. | Report searchable coverage and restore cost; validate fork/derived-data references. |
| Q22 | Which traces became memories, evaluations, or rewards? | Follow source references in derived metadata and external job outputs. | Source version and producer are retained; deletion/forgetting policy covers descendants. |

### Token and roundtrip definitions

Use actual model requests as the initial roundtrip measure. Keep provider request
IDs, usage units, model identity, and retry outcomes so a later provider-specific
cost calculation is reproducible. Question-level cost may include input/output,
cache reads/writes, and explicitly attributed compact or child-agent calls.

Test a turn with two parallel tools, a retried model request, a subagent, and a
compact operation. Distinguish model calls, tool calls, and sequential dependency
depth. Preserve unknown usage as NULL and report coverage. Provider aggregate
spans can validate totals; aggregate and leaf usage must not both be summed.

### Topic analysis and anomaly detection

For the [Clio-inspired experiment][clio], sample actual user turns, extract
task/topic facets, cluster, label clusters, and inspect representative source
examples. Track distinct users and publish only clusters meeting the selected
reporting threshold. Also test conversation-level facets assembled from several
turns, so the chosen analysis unit is explicit. The [Clio paper][clio-paper] is the
reference for the wider analysis and privacy evaluation; the first demo measures
topic quality, source traceability, and the chosen reporting threshold.

For off-topic detection, establish the reference task and which steps are eligible
for comparison. Compare a simple similarity baseline with a contextual judge over
reviewed positive/negative examples. Record false positives from debugging,
delegation, and exploratory tool calls. Test useful selected evidence embeddings
before adding vectors to every step.

## Agent-facing loop and measurements

Start by exercising the target build's SDK directly. A thin tool wrapper may
expose four proposed operations: search turns, search execution evidence, read
history/evidence, and write a named analysis result. Record wrapper logic and
database calls separately, so the evaluation captures API integration cost.

Search results return stable IDs, source revision, a bounded evidence preview,
coverage, and a way to fetch more. A preview budget limits what the agent receives;
it does not truncate stored or searchable content. Large results can be read by
path/range after selection. Evaluate successful task completion, API retries,
database roundtrips, returned bytes, and tokens spent interpreting results.

| Variant | What to measure against the same data |
| --- | --- |
| Grep baseline | Full-text coverage, scanned bytes, latency, and duplicate projection size. |
| JSON Grep | Equivalent matches, correct leaf identity, payload/index size, and update cost. |
| Application key sets vs semi join | Recall, top-K correctness, key transfer, candidate count, and latency. |
| Optional BM25 | Quality of ranked lexical discovery, index build time, disk/memory, ingestion throughput. |
| Selective dense embeddings | Question/answer usefulness; ingestion/search cost at several populated fractions; nullable-field storage and index overhead. |
| Selected step embeddings | Improvement on failure/summary/image-description queries relative to turn-only vectors. |

For null-vector experiments, record actual segment/index sizes, memory, load time,
and write volume. Do not replace NULL with zero vectors. For BM25, document the
chosen text representation and analyzer; verbatim error lookup and ranked
natural-language retrieval answer different benchmark questions.

[grep]: https://github.com/milvus-io/milvus/blob/636119a285c462e5e9e7e4c8907a40bc9a0dbf95/docs/design-docs/design_docs/20261008-segcore-grep-ripgrep-integration.md
[join]: https://github.com/milvus-io/milvus/blob/636119a285c462e5e9e7e4c8907a40bc9a0dbf95/docs/design-docs/design_docs/20260708-vector-anchored-join.md
[clio]: https://www.anthropic.com/news/clio
[clio-paper]: https://arxiv.org/abs/2412.13678
