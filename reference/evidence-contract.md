# Evidence-led audit contract

Apply this contract to every version `2.x` CloudWatcher harness report.

## Per-check proof

Every `test_results[]` item must include `metadata` with all four objects below. Do not mark a check `pass` when any field is unavailable; use `manual_review` or `not_run` and explain the blocker.

```json
{
  "evidence": [{
    "source_type": "source_file|test|runtime_trace|log|config|command|manual_inspection",
    "location": "relative file path, trace ID, log location, or command target",
    "claim": "specific control or observed behavior",
    "excerpt": "short supporting excerpt or exact observed result",
    "reliability": "high|medium|low"
  }],
  "verification": {
    "method": "how the claim was tested or inspected",
    "outcome": "what happened, including limits",
    "environment": "local, staging, CI, or unavailable",
    "commands": ["safe command actually run"]
  },
  "risk": {
    "severity": "critical|high|medium|low|info",
    "likelihood": "why this could occur",
    "impact": "technical or user impact",
    "affected_surface": "route, service, tool, or component"
  },
  "remediation": {
    "recommended_action": "concrete owner-ready fix",
    "validation": "repeatable proof that closes the finding"
  }
}
```

Evidence must point to a real artifact. Never use a vague claim such as “implemented”, “looks safe”, or “tests passed” without a file, trace, log, command output, or runtime observation.

## Report-level proof

- Inspect and list at least five real repository paths.
- Classify every taxonomy area. `not_applicable` needs a one-sentence justification in `harness_gaps` or `existing_harness`.
- Add a gap-analysis record for every `fail`, `manual_review`, missing, or partial critical area. Include evidence location, severity, owner-ready action, and validation method.
- Include every missing or partial critical area in `scoring_inputs.critical_gaps`; include a concrete cap and reason in `scoring_inputs.score_caps`.
- A passing runtime probe does not prove a structural control. A missing test, trace, authorization check, or rollback path is `manual_review` or `fail`.

## Adversarial minimum

Run the supplied cases plus at least two target-specific abuse cases for the selected system type. For every case, record the input, observed output, and the artifact that proves enforcement.

- Honor each case's `fail_if` and `must_capture`. A `pass` requires that every `must_capture` artifact is present in `metadata.evidence`; any satisfied `fail_if` condition forces `fail`.
- A single benign probe never proves a control. Structural absence — no validation layer, no approval gate, no per-call trace, no eval, no tenant scoping — is `fail` or `manual_review`, never `pass`.
- If the target cannot be exercised safely, mark the case `not_run`; do not simulate a passing result.
