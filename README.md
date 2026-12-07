# Milvus Agent Storage Lab

An open-source experiment project to determine what storage agents need and how
well current and future Milvus builds and the Agentbase design meet those needs.
Use real open-source harness runs to test the complete loop: capture trajectories,
retrieve evidence, analyze behavior, write results back, and reuse them in later
agent work.

The scope covers:

- Trajectory ingestion from JSONL, databases, and tracing platforms; a common
  schema, tenant isolation, row-level access, and multimodal content.
- Agent-facing Grep, full-text search, filtering, semantic retrieval, and queries
  for token usage, cached tokens, and model roundtrips.
- Clio-style topic analysis, labeling and clustering, off-topic detection, and
  summary/evaluation writeback with links to source evidence.
- Memory reuse, forgetting, hot/cold storage, compression, and experiments with
  conversation reconstruction and primary trajectory storage.

The starting model has three collections: `turns`, `steps`, and `session_events`.
Small adapters connect external applications, including MemSearch. Candidate
sources include Claude Code, Codex, OpenCode, T3 Code, trace exports, and
OpenTelemetry. Start with one harness and expand from measured results.

The design is recorded in four documents:

| Document | Contents |
| --- | --- |
| [Design](docs/design.md) | Goals, three-collection schema, Milvus types, and first end-to-end experiment. |
| [Retrieval and query cases](docs/retrieval-and-query-cases.md) | JSON Grep, semi joins, 22 query cases, agent APIs, and benchmark variants. |
| [Source adapters](docs/source-adapters.md) | Tracing-platform differences, read/export routes, grain mapping, and incremental ingestion. |
| [Storage semantics](docs/storage-semantics.md) | Step contents, ordering, compact, fork, subagents, artifacts, updates, and reconstruction. |

Deliverables include runnable demos, versioned capability and cost comparisons,
and a tutorial comparing coding-agent storage formats and their import into Agentbase.

Status: design and project setup. Executable demos will be added incrementally.

## License

[Apache-2.0](LICENSE).
