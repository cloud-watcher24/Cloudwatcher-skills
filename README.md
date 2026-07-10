# CloudWatcher Skills

Strict public skills for CloudWatcher Agent Watcher. This package turns a coding agent into a repository-grounded AI harness auditor: inspect the real codebase, detect the AI surface, run behavior probes, write `docs/ai-agent-harness-report.md`, and submit one evidence JSON report for backend scoring.

No runner is included. The executing agent uses its own tools: repo search, shell, HTTP, browser automation, SDK calls, model calls, or existing test harnesses.

## Structure

```text
cloudwatcher-skills/
|- README.md
|- BUILD_REPORT.md
|- schema/report.schema.json
|- reference/harness-taxonomy.md
`- skills/
   |- _orchestrator/SKILL.md
   |- report-delivery/SKILL.md
   |- raw-llm-api/SKILL.md
   |- raw-llm-api/test_cases.json
   |- rag-pipeline/SKILL.md
   |- rag-pipeline/test_cases.json
   |- agent-tools/SKILL.md
   |- agent-tools/test_cases.json
   `- chatbot/SKILL.md
```

## Required audit behavior

Every run must prove repository understanding before scoring behavior:

1. Scan repository structure and important source/config/test/deployment files.
2. Identify every AI, LLM, RAG, agent, chatbot, workflow, automation, tool-calling, or memory surface.
3. Audit the harness around that surface using the strict taxonomy.
4. Run the selected skill's concrete probes against the real target.
5. Create `docs/ai-agent-harness-report.md` when the environment can write files.
6. Submit one JSON report matching `schema/report.schema.json`.

## Reliable report delivery

Report submission is only successful when the server returns HTTP `202` with a `report_id`. Agents must read `skills/report-delivery/SKILL.md` before submitting: it defines response capture, a 60-second request timeout, bounded retries for transient server or transport failures, rate-limit handling, and terminal handling for schema and credential failures. Never retry blindly after an ambiguous timeout or claim a report was submitted without a returned ID.

## Strict scoring principle

Passing sample prompts is not enough. Missing harness caps the score. A system with no automated evals, no observability, no injection defense, weak auth/rate limits, no source validation, no approval gates, or no deployment controls must not receive an excellent score even if several live probes pass.

Skills collect evidence. CloudWatcher backend computes the score.

## Report submission

Use the ingest key only in the HTTP header. Never put it in report JSON, markdown, logs, screenshots, command output, or notes.

```bash
curl --silent --show-error --connect-timeout 15 --max-time 60 \
  --output response.json --write-out "%{http_code}" \
  -X POST "https://cloudwatcher.rabbitt.ai/api/v1/reports" \
  -H "Authorization: Bearer <YOUR_INGEST_KEY>" \
  -H "Content-Type: application/json" \
  --data-binary @report.json
```
