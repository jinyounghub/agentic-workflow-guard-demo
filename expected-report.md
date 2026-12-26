# Agentic Workflow Guard Report

**Review required**

| Workflows scanned | With AI actions | Items to review | Inventory only |
| ---: | ---: | ---: | ---: |
| 3 | 3 | 5 | 3 |

- Active findings: 8 (including inventory)
- Suppressed findings: 0
- Baselined findings: 0

Active by severity: 2 critical, 1 high, 2 medium, 3 low.

## Items to review

| Rule | Severity | Status | Location | Finding |
| --- | --- | --- | --- | --- |
| [R104](https://github.com/jinyounghub/agentic-workflow-guard/blob/v0.3.0/docs/rule-catalog.md#r104) | critical | active | demo-workflows/agent-output-to-script.yml:19:23 | AI output flows into a script step |
| [R105](https://github.com/jinyounghub/agentic-workflow-guard/blob/v0.3.0/docs/rule-catalog.md#r105) | critical | active | demo-workflows/agent-output-to-script.yml:19:23 | AI output flows into a sensitive sink |
| [R101](https://github.com/jinyounghub/agentic-workflow-guard/blob/v0.3.0/docs/rule-catalog.md#r101) | high | active | demo-workflows/untrusted-issue-prompt.yml:16:20 | Untrusted GitHub context reaches AI prompt |
| [R107](https://github.com/jinyounghub/agentic-workflow-guard/blob/v0.3.0/docs/rule-catalog.md#r107) | medium | active | demo-workflows/agent-output-to-script.yml:14:15 | AI action uses a floating version |
| [R107](https://github.com/jinyounghub/agentic-workflow-guard/blob/v0.3.0/docs/rule-catalog.md#r107) | medium | active | demo-workflows/untrusted-issue-prompt.yml:14:15 | AI action uses a floating version |

## AI action inventory

Inventory records AI usage. Its severity still counts toward `fail-on`.

| Rule | Severity | Status | Location | Finding |
| --- | --- | --- | --- | --- |
| [R001](https://github.com/jinyounghub/agentic-workflow-guard/blob/v0.3.0/docs/rule-catalog.md#r001) | low | active | demo-workflows/agent-output-to-script.yml:14:15 | AI action detected |
| [R001](https://github.com/jinyounghub/agentic-workflow-guard/blob/v0.3.0/docs/rule-catalog.md#r001) | low | active | demo-workflows/read-only-ai-summary.yml:13:15 | AI action detected |
| [R001](https://github.com/jinyounghub/agentic-workflow-guard/blob/v0.3.0/docs/rule-catalog.md#r001) | low | active | demo-workflows/untrusted-issue-prompt.yml:14:15 | AI action detected |

## Details

### [R104](https://github.com/jinyounghub/agentic-workflow-guard/blob/v0.3.0/docs/rule-catalog.md#r104): AI output flows into a script step

- Severity: critical
- Status: active
- Confidence: high
- Location: demo-workflows/agent-output-to-script.yml:19:23
- Fingerprint: `6c4ba5429158b60fff152642`
- Message: A later run step consumes output from AI step "ai".
- Recommendation: Treat AI output as untrusted data. Do not execute it directly; validate it, store it as an artifact, or require human approval before script execution.
- Evidence: `source: steps.ai.outputs.response`, `sink: run step "Execute agent output"`, `flow: direct expression -> run`
- References: https://arxiv.org/pdf/2605.07135

### [R105](https://github.com/jinyounghub/agentic-workflow-guard/blob/v0.3.0/docs/rule-catalog.md#r105): AI output flows into a sensitive sink

- Severity: critical
- Status: active
- Confidence: high
- Location: demo-workflows/agent-output-to-script.yml:19:23
- Fingerprint: `275045a14f2621dd8ab54c77`
- Message: Agent-derived output is passed to a privileged CLI or deployment command.
- Recommendation: Separate AI analysis from privileged operations. Use allowlisted commands, human approval, and typed inputs rather than free-form model output.
- Evidence: `source: steps.ai.outputs.response`, `sink: run step "Execute agent output"`, `flow: direct expression -> run`, `sink: bash -c - Executes a dynamically constructed shell command.`
- References: https://arxiv.org/pdf/2605.07135

### [R101](https://github.com/jinyounghub/agentic-workflow-guard/blob/v0.3.0/docs/rule-catalog.md#r101): Untrusted GitHub context reaches AI prompt

- Severity: high
- Status: active
- Confidence: high
- Location: demo-workflows/untrusted-issue-prompt.yml:16:20
- Fingerprint: `acaaba5903f414983b178238`
- Message: AI action input "prompt" includes untrusted GitHub event context.
- Recommendation: Do not pass raw issue, PR, comment, or commit content directly as agent instructions. Quote it as data, summarize in a read-only phase, or require maintainer approval before privileged steps.
- Evidence: `github.event.issue.body: Issue bodies can contain prompt-injection instructions.`
- References: https://www.aikido.dev/blog/promptpwnd-github-actions-ai-agents, https://arxiv.org/pdf/2605.07135

### [R107](https://github.com/jinyounghub/agentic-workflow-guard/blob/v0.3.0/docs/rule-catalog.md#r107): AI action uses a floating version

- Severity: medium
- Status: active
- Confidence: high
- Location: demo-workflows/agent-output-to-script.yml:14:15
- Fingerprint: `8a48da9f74572366f8b3c9f3`
- Message: AI action actions/ai-inference is not pinned to a full commit SHA.
- Recommendation: Pin third-party AI actions to a full commit SHA and review updates intentionally.
- Evidence: `uses: actions/ai-inference@v1`
- References: https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions

### [R107](https://github.com/jinyounghub/agentic-workflow-guard/blob/v0.3.0/docs/rule-catalog.md#r107): AI action uses a floating version

- Severity: medium
- Status: active
- Confidence: high
- Location: demo-workflows/untrusted-issue-prompt.yml:14:15
- Fingerprint: `ab0e43fe5ecdedf42046df08`
- Message: AI action openai/codex-action is not pinned to a full commit SHA.
- Recommendation: Pin third-party AI actions to a full commit SHA and review updates intentionally.
- Evidence: `uses: openai/codex-action@v1`
- References: https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions

### [R001](https://github.com/jinyounghub/agentic-workflow-guard/blob/v0.3.0/docs/rule-catalog.md#r001): AI action detected

- Severity: low
- Status: active
- Confidence: high
- Location: demo-workflows/agent-output-to-script.yml:14:15
- Fingerprint: `3cd2c8fcf0e358e3354086c7`
- Message: AI-related action actions/ai-inference is used in job command.
- Recommendation: Review the AI step prompt boundary, token permissions, secrets, and any downstream script usage.
- Evidence: `uses: actions/ai-inference@v1`, `source: catalog`, `confidence: high`, `kind: ai-inference`, `lastVerified: 2026-07-05`, `docs: https://github.com/actions/ai-inference`
- References: https://github.com/actions/ai-inference, https://github.com/actions/ai-inference/blob/main/action.yml

### [R001](https://github.com/jinyounghub/agentic-workflow-guard/blob/v0.3.0/docs/rule-catalog.md#r001): AI action detected

- Severity: low
- Status: active
- Confidence: high
- Location: demo-workflows/read-only-ai-summary.yml:13:15
- Fingerprint: `e520c2ecd86c0d92cfe61870`
- Message: AI-related action openai/codex-action is used in job summarize.
- Recommendation: Review the AI step prompt boundary, token permissions, secrets, and any downstream script usage.
- Evidence: `uses: openai/codex-action@1111111111111111111111111111111111111111`, `source: catalog`, `confidence: high`, `kind: coding-agent`, `lastVerified: 2026-07-05`, `docs: https://github.com/openai/codex-action`
- References: https://github.com/openai/codex-action, https://github.com/openai/codex-action/blob/main/action.yml

### [R001](https://github.com/jinyounghub/agentic-workflow-guard/blob/v0.3.0/docs/rule-catalog.md#r001): AI action detected

- Severity: low
- Status: active
- Confidence: high
- Location: demo-workflows/untrusted-issue-prompt.yml:14:15
- Fingerprint: `24dc4d8f7e0eebd0d63f7916`
- Message: AI-related action openai/codex-action is used in job triage.
- Recommendation: Review the AI step prompt boundary, token permissions, secrets, and any downstream script usage.
- Evidence: `uses: openai/codex-action@v1`, `source: catalog`, `confidence: high`, `kind: coding-agent`, `lastVerified: 2026-07-05`, `docs: https://github.com/openai/codex-action`
- References: https://github.com/openai/codex-action, https://github.com/openai/codex-action/blob/main/action.yml
