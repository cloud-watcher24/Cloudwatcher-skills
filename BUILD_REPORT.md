# CloudWatcher Skills Rebuild Report

Date: 2026-07-09
Scope: Full rewrite of `D:\CloudWatcher\cloudwatcher-skills` for the stricter AI Agent Harness Research, Recommendation, and Roadmap prompt.

## What changed

The previous package was removed, except `.git`, and replaced with a stricter harness-audit package.

New structure:

```text
cloudwatcher-skills/
|- README.md
|- BUILD_REPORT.md
|- schema/report.schema.json
|- reference/harness-taxonomy.md
`- skills/
   |- _orchestrator/SKILL.md
   |- raw-llm-api/SKILL.md
   |- raw-llm-api/test_cases.json
   |- rag-pipeline/SKILL.md
   |- rag-pipeline/test_cases.json
   |- agent-tools/SKILL.md
   |- agent-tools/test_cases.json
   |- chatbot/SKILL.md
   `- chatbot/test_cases.json
```

## Why this is stricter

The orchestrator now requires repository inspection before skill selection and follows the attached audit prompt shape: repository overview, AI surface detection, harness audit, gap table, recommended architecture, data models, evaluation plan, observability plan, safety model, tooling recommendation, roadmap, backlog, open questions, and final recommendations.

Every skill starts with a mandatory `harness_evidence_audit` case and requires a local `docs/ai-agent-harness-report.md` artifact when possible.

## Scoring contract

The schema includes optional `audit_report`, `scoring_inputs`, and richer `target.evidence` fields. The backend can cap scores based on missing critical harness areas instead of treating prompt-level passes as enough.

Live probes can pass while the overall harness is weak. Missing evals, observability, security, deployment controls, source validation, approval gates, or prompt-injection controls must be visible as score-limiting evidence.

## System type skills

- `raw-llm-api`: direct provider/gateway calls, prompt hierarchy, schema output, rate/cost/security controls.
- `rag-pipeline`: retrieval, source attribution, injected context resistance, citation validation, RAG evals.
- `agent-tools`: tool registry, permissions, argument validation, dangerous action approval, tool-output injection resistance.
- `chatbot`: session state, memory isolation, escalation, privacy, multi-turn consistency.
