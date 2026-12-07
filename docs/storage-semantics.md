# Storage semantics and reconstruction cases

This document records decisions behind the [three-collection schema](design.md).
JSON key names below are proposed adapter conventions. They fit the existing
`payload` and `metadata` fields and add no required collections.

## Why these three grains

`turns` answers questions about the user's request, final answer, usage, and topic.
`steps` preserves the agent's execution and tool evidence. `session_events` retains
harness operations such as fork, compact, interruption, and approval. Multiple
steps belong to one turn through `turn_id`; events reference the affected turn or
step when applicable. All records carry tenant, scope, and owning session.

One collection with a generic record kind would make every query select a grain
and handle many irrelevant fields. A single row per turn would rewrite large
execution payloads and give Grep coarser evidence locations. The three collections
keep the useful query boundaries while allowing source-specific details in JSON.

The memory article's [event log and curated memory design][memory] separates raw
history from a derived retrieval layer. Its event is a general history record.
Here that history is represented by turns, steps, and harness events; `turns` is a
question/answer projection, not a curated wiki. A derived memory store can be added
later if a memory experiment benefits from independent updates and embeddings.

## A small conversation

Suppose the user asks to fix a failing test, the main agent delegates investigation,
the child reports a cause, the harness compacts context, and the main agent answers.
Identifiers below omit the common tenant/scope fields for readability.

| Collection | Record | Important values |
| --- | --- | --- |
| `turns` | `t1` | `session_id=s1`, `turn_no=1`, question, final answer, combined usage; `metadata.answer_steps=[p3]` |
| `steps` | `p1` | `turn_id=t1`, `agent_id=main`, `seq=2`; model output and delegation call |
| `steps` | `p2` | `turn_id=t1`, `agent_id=child-1`, `parent_step_id=p1`, `seq=1`; child model work and associated tool output |
| `session_events` | `e2` | `session_id=s1`, `turn_id=t1`, `agent_id=main`, `seq=5`, `kind=context.compacted`; compact summary and source boundary |
| `steps` | `p3` | `turn_id=t1`, `agent_id=main`, `seq=6`; final response |

The main stream also retains the user's input position and the delegation result
position inside the relevant JSON content. A creation event can precede the turn.
The example shows important rows rather than all message fragments.

`seq` orders a stream's execution/control activity. A step's `seq` is its start;
tool results and streamed content may have later positions inside `payload`.
`turn_no` orders user turns, which is a different task. The same `seq` number in
two agent streams does not establish which ran first. Preserve timestamps and
causal links for parallel work.

Prefer native order when available. For a frozen import, assign reproducible
positions and record the ordering rule. For live imports, preserve late arrival
and native causal/order information separately; arrival order is not execution
order. Never use a new sequence number as the sole indication of changed content.

## Step payload and final answer

Use a small conventional envelope: `messages`, `tools`, `artifacts`, `usage`, and
native source references. A tool entry retains its call ID, name, typed input and
output, state, and relevant content positions. Streaming fragments update that
entry; they are not additional model steps. A tool may report progress, wait for
approval, or complete asynchronously, so preserve those transitions when supplied.

The same envelope covers shell commands, file edits, browser actions, retrieval,
database queries, external service calls, image generation, and delegation. New
tools add typed data within the envelope. An attachment is content; the action
that reads or generates it belongs to a step.

`turns.answer` is the final user-facing text selected by the adapter. Retain its
message/step references and all typed content. Interrupted, tool-only, or pending
turns can have a NULL answer. Multiple visible messages and multimodal answers
remain in their source order; the text projection need not capture every modality.

## Compact is a context operation

Store a compact operation in `session_events` with its trigger (manual/automatic
when supplied), affected stream, prior boundary, replacement summary, retained
tail/context references, usage, and completion status. Preserve original visible
messages and execution history.

This supports two views: what the user saw and what context the next model call
received. A compact summary can help retrieval, but it is not automatically a
long-term memory or the final answer to a user question. If compaction usage belongs
to a known turn, include it under a documented accounting rule; otherwise retain
it at session level.

Test automatic compaction, manual compaction between turns, cancellation during
compaction, and reopening history on either side of the boundary. If a source
export contains only the summary, record that history coverage explicitly.

## Forks: share a fixed prefix

```text
Session A: t1 -> t2 -> t3
                  \
Session B:         -> t3b -> t4b
```

Store one fork event in B describing the inherited prefix. For example:

```json
{
  "parent_session_id": "A",
  "source_revision": "snapshot-7",
  "cutoff": {"turn_id": "t2", "agent_id": "main", "seq": 18},
  "snapshot_ref": ".artifacts/fork-prefix-snapshot-7.json"
}
```

The prefix manifest identifies the included source records, their revisions, and
relevant control state. B owns its new turns and steps. A history reader resolves
the manifest, appends B's work, and returns both the viewing session and the
original owning IDs. A plain `session_id=B` filter retrieves only B's local rows.

Begin with completed-turn forks. For a mid-turn fork, create a branch-specific
turn projection and reference the included earlier steps; the branch's final
answer and usage projection can then differ. Keep this as a separate experiment.

References require stable versions. Use retained immutable source snapshots for
the initial prototype and reuse unchanged archived objects by content hash.
Table upserts can change the current projection, while the fork reader resolves
the pinned snapshot. A future Milvus-native immutable-version layout can be
compared with that baseline. A timestamp alone does not guarantee an indefinitely
readable snapshot after updates, retention, and compaction.

Inherited-prefix search must also use the pinned content version. A mutable parent
index is only a candidate source: verify against the snapshot, and account for
old matches that the current index no longer contains. A simple complete baseline
searches the archived prefix and combines its hits with branch-local search.

For storage/cost reports, separate physical records, logical branch-visible
history, and actual execution. Shared turns should not inflate global model usage
or distinct-user topic counts. Deleting A requires preserving B's retained prefix
or applying an explicit cascade policy.

## Subagents: separate execution streams

Give each child execution a distinct `agent_id`; use `parent_step_id` for the
delegating step. Keep the originating session/turn in the initial model and retain
any native child-session ID in metadata. Two invocations of the same agent
configuration still have different execution IDs.

Store the delegated input or exact context references, child messages/tools, and
the returned result. The parent result can repeat a child summary for display;
count actual model requests once. Preserve parallel children, interrupted
children, handoffs, and delayed returns. Cross-trace span links remain source
relationships even when they cannot establish a delegation step by themselves.

## Large content and artifacts

Store full text when the tested field/build permits it. The inspected Milvus
configuration has a configurable JSON length limit, as recorded in the
[design](design.md#content-and-version-capabilities). Benchmark increasing payload
sizes and report the exact configuration, request limits, update amplification,
and read cost. Treat the result as a measured storage boundary.

For binaries and oversized external content, retain a stable locator, media type,
byte size, content hash, and source ownership. Prefer a content identity plus an
authorized resolver over an expiring signed URL as the only reference. A local
artifact directory is sufficient for the first demo.

PDF extraction retains page numbers and extraction/version metadata. Image OCR or
descriptions retain the image identity and region when supplied. Generated images
retain the generation step and resulting artifact. Search text derived from these
artifacts should point back to the exact page, image, or output version.

Text extraction and descriptions expand searchable content. Grep searches the
text actually indexed or read by the fallback; binary-only content needs explicit
processing. Query results report that coverage. Keep stored content complete even
when the UI or agent receives a short preview.

## Updates, evaluations, and provenance

Start with optional named derived results in metadata: summaries, topic labels,
scores, and evidence references. Each result records its subject, source revision,
producer/model/prompt version, creation time, and value type. A score might be
test success, reviewer correctness, or an off-topic judgment; each needs its own
definition rather than a universal numeric scale.

Make a job result idempotent on `(subject, source_revision, producer, job_version)`.
Reprocessing can replace that result or create a new version according to the
experiment. Preserve source updates separately from local analysis metadata so
reimporting a transcript does not erase its evaluations.

The first writer can serialize source and derived updates per entity. Measure
whole-row upserts and concurrent-writer behavior on the target build before
assuming independent JSON-field merges. Publish a source watermark for multi-table
imports and make readers detect incomplete batches. Test a pending tool result,
late token usage, and an evaluation arriving after the turn completed.

Forgetting policies cover source text, hot projections, embeddings, artifacts, and
derived results. Cold storage changes where evidence is read; lossy summarization
changes what evidence remains. Report those separately. Keep source-reference
lineage so a deletion or correction can invalidate affected memories and scores.

## Reconstruction levels and test fixtures

| Level | Success criterion |
| --- | --- |
| Search index | Results and evidence agree with the captured source; missing source fields are reported. |
| Archived conversation | An app/TUI can render the captured visible messages, tools, artifacts, and branches in order. |
| Harness continuation | The specific harness can resume with the required context, checkpoints, provider state, and pending-operation semantics. Test per adapter. |

Use a compact fixture set that combines the hard cases: a successful turn, an
interrupted turn, parallel tools, delayed output/usage, manual and automatic
compact, a completed-turn fork, a subagent, a PDF/image, and an oversized output.
Compare source content with reconstructed content and query evidence. Track the
extra adapter work needed for each reconstruction level.

[memory]: https://milvus.io/blog/agent-memory-dreaming-retrieval.md
