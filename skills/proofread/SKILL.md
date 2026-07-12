---
name: proofread
description: Codex adapter for the end-to-end Proofreader workflow. Use when the user asks to run a full paper proof audit, pre-submission self-review, or "proofread" pass on a PDF, LaTeX source, paper directory, or prepared paper context.
version: 0.1.0
---

# Skill: Proofread

This is the Codex entry point for the Claude command documented in
[`commands/proofread.md`](../../commands/proofread.md).

Before acting, read that command file completely and follow its pipeline. Treat the
user's natural-language request as the command arguments that the Claude version
called `$ARGUMENTS`.

## Codex adaptation

- There is no required slash command syntax in Codex. Accept requests like
  "Use proofread on papers/my-draft.tex mode=adversarial". If the user does
  not pass `out=`, the upstream command creates a timestamped run directory
  under `proofreader-reports/`.
- Use the existing Codex skills `prepare-paper-context`, `evaluate-paper`,
  `audit-proof`, `find-counterexample`, `defend-finding`, `arbitrate-finding`,
  and `writeup-finding` as the pipeline stages.
- When the upstream command says to use the Claude Agent tool, use Codex subagent
  or fresh-context tooling if it is available in the host. If it is not available,
  run the stage inline, continue the workflow, and mark the relevant artifacts
  `independence: degraded`.
- Use Codex filesystem and shell tools for report directory creation, Python
  verification scripts, and file writes. Preserve the upstream report layout.
- If the report directory already exists, ask before overwriting it. For default
  timestamp collisions, bump the timestamp by a minute or append `-1`, `-2`,
  etc.; for explicit `out=` collisions, ask the user how to proceed.

## Invocation examples

```text
Use proofread on papers/my-draft.tex mode=adversarial
Use proofread on papers/my-paper.pdf mode=rigorous
Run a Proofreader pass on this prepared paper context.
```
