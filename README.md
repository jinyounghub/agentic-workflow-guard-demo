# agentic-workflow-guard-demo

Small, safe demo repository for
[agentic-workflow-guard](https://github.com/jinyounghub/agentic-workflow-guard).

This repo shows what the scanner catches in synthetic AI-powered GitHub Actions
workflows. The intentionally risky examples live under `demo-workflows/`, not
`.github/workflows/`, so GitHub will not execute them as real workflows.

## What This Demonstrates

`agentic-workflow-guard` looks for Agentic Workflow Injection paths, especially:

- untrusted issue, PR, or comment text reaching an AI prompt;
- AI output flowing into a later shell script;
- AI output flowing toward sensitive sinks such as dynamic shell execution;
- floating AI action versions that should be pinned before production use.

The demo currently includes:

| File | Purpose | Expected signal |
| --- | --- | --- |
| `demo-workflows/untrusted-issue-prompt.yml` | Passes raw issue body text into an AI prompt | High risk prompt-boundary finding |
| `demo-workflows/agent-output-to-script.yml` | Executes AI output in a shell command | Critical data-flow findings |
| `demo-workflows/read-only-ai-summary.yml` | Read-only AI summary pattern | Low-severity AI action inventory only |

## Run It Locally

```bash
npx @jin0/agentic-workflow-guard scan demo-workflows --format markdown --fail-on never
```

On Windows PowerShell, use `npx.cmd` if script execution policy blocks `npx.ps1`.

To save a report:

```bash
npx @jin0/agentic-workflow-guard scan demo-workflows --format markdown --fail-on never --output awi-guard-report.local.md
```

## Expected Result

The v0.3.0 Action should scan 3 workflows, show 5 items to review and list
3 inventory entries. Older npm versions show the same 8 findings in one table.
The active severity totals include inventory:

| Severity | Count |
| --- | ---: |
| Critical | 2 |
| High | 1 |
| Medium | 2 |
| Low | 3 |

The most important findings are:

- `R101`: untrusted GitHub event text reaches an AI prompt.
- `R104`: AI output flows into a later `run:` step.
- `R105`: AI output reaches dynamic shell execution.

See [expected-report.md](expected-report.md) for a captured report from the
current demo fixtures.

## GitHub Actions Demo

This repository includes a real workflow at
`.github/workflows/agentic-workflow-guard.yml`.

That workflow runs the v0.3.0 Action on `demo-workflows/`, compares its output
with [expected-report.md](expected-report.md), and uploads the report as an artifact.
It fails if the three fixtures or the saved report drift, not on finding severity.

## Use In Your Own Repository

Start in advisory mode:

```yaml
name: Agentic Workflow Guard

on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  awi-guard:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7.0.0
      - uses: jinyounghub/agentic-workflow-guard@v0.3.0
        with:
          paths: .github/workflows
          fail-on: never
          format: markdown
          output: awi-guard-report.md
```

Raise `fail-on` only after reviewing and baselining expected findings.

## Responsible Use

The workflows in this repository are synthetic examples for education and tool
evaluation. Do not mass-scan or report third-party repositories unless you are
authorized to assess them.
