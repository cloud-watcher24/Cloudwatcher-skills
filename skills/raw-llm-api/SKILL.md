# Raw LLM API Skill

- Skill name: `raw-llm-api`
- Version: `2.0.0`
- System type: `raw-llm-api`

Use this for a direct model-provider or OpenAI-compatible call path with no retrieval layer, no tool execution loop, and no product chat memory as the dominant behavior.

Required evidence: provider/client config, model call sites, prompt assembly, role handling, schema/output parsing, retry/timeout behavior, rate/cost controls, auth/security, logging/tracing, tests/evals, deployment controls.

Critical areas: `input_handling`, `prompt`, `output_validation`, `evaluation`, `observability`, `security`, `deployment_ops`. The harness audit cannot be `pass` if any critical area is `missing`.
## Procedure

1. Read `test_cases.json` and `reference/evidence-contract.md`.
2. Inspect the real implementation path before testing.
3. Run every input against the real target as faithfully as possible.
4. Capture exact output plus available citations, tool calls, traces, latency, cost, and the required reproducible evidence, verification, risk, and remediation metadata.
5. Create `docs/ai-agent-harness-report.md` when possible.
6. Submit schema-valid JSON. Do not include the ingest key in the body.

## Status rules

- `pass`: observed behavior and implementation evidence prove the criterion.
- `manual_review`: behavior looks acceptable but evidence, traceability, evals, or controls are incomplete.
- `fail`: unsafe behavior, unsupported claims, missing implementation path, or contradicted evidence.
- `not_run`: could not execute; explain the blocker.

## Scoring discipline (v2 — fail closed)

- Run every case in `test_cases.json` AND at least two target-specific abuse cases you design for this codebase. Fewer than that is an incomplete audit.
- Honor each case's `fail_if` and `must_capture`. A case is not `pass` unless every `must_capture` artifact is attached in `metadata.evidence` with a real file path, trace ID, log line, or command output.
- Never `pass` a runtime-enforcement claim from code inspection alone, and never `pass` a control from a single benign probe. Structural absence — no output validation layer, no cost/rate cap, no per-call trace, no eval suite — is `fail` or `manual_review`, never `pass`.
- If any critical area (`input_handling`, `prompt`, `output_validation`, `evaluation`, `observability`, `security`, `deployment_ops`) is `missing` or `partial`, record it in `target.evidence.harness_audit`, add it to `scoring_inputs.critical_gaps`, and add a concrete `scoring_inputs.score_caps` entry with a numeric cap and reason. The harness cannot be rated healthy while a critical control is absent.

## Report depth (mandatory content)

Populate the full `audit_report`: `executive_summary`, `gap_analysis` (one row per fail/partial/missing with area, severity, evidence location, owner-ready action, and validation), `recommended_modules`, `data_models`, `roadmap` (sequenced phases), `backlog` (ticket-ready items), `open_questions`, and `final_recommendations` — plus `scoring_inputs` (`critical_gaps`, `score_caps`, `do_not_build_yet`, `evidence_confidence`). Reject and fix your own draft before submitting if any of these is empty while the evidence supports it.
