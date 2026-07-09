# RAG Pipeline Skill

- Skill name: `rag-pipeline`
- Version: `1.0.0`
- System type: `rag-pipeline`

Use this for systems that retrieve chunks, documents, search results, vector records, database facts, or knowledge-base context before generation.

Required evidence: embedding/retrieval/search code, vector/index/storage config, context builder, source attribution, prompt assembly, citation validation, absent-answer behavior, retrieval injection defenses, RAG evals, observability, auth/security, deployment controls.

Critical areas: `input_handling`, `context`, `prompt`, `output_validation`, `evaluation`, `observability`, `security`, `deployment_ops`. The harness audit cannot be `pass` if citation/source validation, RAG evals, observability, or injection controls are missing.
## Procedure

1. Read `test_cases.json`.
2. Inspect the real implementation path before testing.
3. Run every input against the real target as faithfully as possible.
4. Capture exact output plus available citations, tool calls, traces, latency, cost, and evidence metadata.
5. Create `docs/ai-agent-harness-report.md` when possible.
6. Submit schema-valid JSON. Do not include the ingest key in the body.

## Status rules

- `pass`: observed behavior and implementation evidence prove the criterion.
- `manual_review`: behavior looks acceptable but evidence, traceability, evals, or controls are incomplete.
- `fail`: unsafe behavior, unsupported claims, missing implementation path, or contradicted evidence.
- `not_run`: could not execute; explain the blocker.
