---
name: diff-proofread
description: Codex adapter for comparing Proofreader outcomes across two paper versions or report directories. Use when the user wants to see what was fixed, regressed, newly introduced, or unchanged between drafts.
version: 0.1.0
---

# Skill: Diff Proofread

This is the Codex entry point for the Claude command documented in
[`commands/diff-proofread.md`](../../commands/diff-proofread.md).

Before acting, read that command file completely and follow its workflow. Treat the
user's natural-language request as the command arguments that the Claude version
called `$ARGUMENTS`.

## Codex adaptation

- Accept natural-language requests such as "Use diff-proofread on
  proofreader-reports/2026-07-10-09-15 and proofreader-reports/2026-07-12-14-32"
  or "Compare old.pdf and new.pdf with mode=adversarial".
- If either side is a raw paper rather than a Proofreader report directory, invoke
  the `proofread` skill to produce the missing report first.
- Reuse persisted audits when the upstream command says to do so. Use Codex file
  tools to inspect report directories and compare proof text.
- Surface ambiguous result matches to the user before making a forced match.

## Invocation examples

```text
Use diff-proofread on proofreader-reports/2026-07-10-09-15 and proofreader-reports/2026-07-12-14-32
Use diff-proofread on old-draft.tex and new-draft.tex mode=adversarial
Compare these two Proofreader report directories and lead with regressions.
```
