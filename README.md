# Milvus Agent Storage Lab

Prototypes and demos for evaluating how current and future Milvus builds store,
search, and reconstruct agent conversations and execution history.

The project explores three collections: `turns` for questions and answers, `steps`
for agent execution, and `session_events` for harness operations. It uses real
harness logs first and can serve external applications, including MemSearch.

Read the [design](docs/design.md) for the data model and initial experiments.

Initial adapters will target Claude Code, Codex, OpenCode, and T3 Code, followed by
trace exports and OpenTelemetry. Each experiment will record its Milvus version,
configuration, dataset, and results.

Status: design and project setup. Executable demos will be added incrementally.

## License

[Apache-2.0](LICENSE).
