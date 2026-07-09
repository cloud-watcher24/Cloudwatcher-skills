# Harness Taxonomy

Use only these statuses:

- `present`: implemented and evidenced by concrete files, tests, runtime output, logs, or traces.
- `partial`: exists but is incomplete, weakly enforced, untested, uncentralized, or not production-ready.
- `missing`: applicable and no real implementation was found.
- `not_applicable`: genuinely irrelevant for the target system.

## Areas

1. `input_handling`: validation, normalization, authz, rate limits, abuse protection, prompt-injection filtering.
2. `context`: context builder, retrieval, ranking, source attribution, token budgeting, stale-context controls.
3. `prompt`: templates, versioning, role separation, testing, change history, environment-specific prompts.
4. `tool_calling`: registry, schemas, permissions, argument validation, result validation, retries, timeouts, rollback, dangerous-tool classification.
5. `planning_orchestration`: planner/executor flow, state machine, step tracking, loop controls, queues, failure recovery.
6. `state_management`: task/session/run state, pending confirmations, retry counts, dead-letter handling, resume support.
7. `memory`: short-term and long-term memory, user/project memory, update/delete rules, privacy controls, source references.
8. `output_validation`: JSON/schema validation, groundedness checks, citation checks, policy checks, business-rule validation, refusals.
9. `evaluation`: unit tests, golden sets, eval runner, jailbreak tests, tool/RAG tests, regression gates, human review.
10. `observability`: structured logs, prompts/responses metadata, tool logs, trace IDs, latency, tokens, cost, failure analytics.
11. `security`: secrets, auth, isolation, PII, redaction, SSRF/file-upload/sandbox controls, audit logs.
12. `human_in_loop`: approvals, draft-before-send, review queues, escalation, override, user-visible action explanation.
13. `deployment_ops`: env separation, CI/CD, health checks, rollback, feature flags, provider fallback, cost controls.

A system cannot score as production-ready when critical applicable areas are missing. Use `scoring_inputs.score_caps` to make caps explicit when severe gaps are found.
