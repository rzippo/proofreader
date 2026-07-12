---
name: find-counterexample
description: Codex adapter for the counterexample-hunting agent. Use when the user or Proofreader pipeline wants to try to break a theorem, lemma, or audit finding with executable checks.
version: 0.1.0
---

# Skill: Find Counterexample

This is the Codex entry point for the agent prompt documented in
[`agents/find-counterexample.md`](../../agents/find-counterexample.md).

Before acting, read that agent file completely and follow its process.

## Codex adaptation

- If Codex subagent or fresh-context tooling is available, use it so the iterative
  search remains isolated from the parent workflow. If not, run the search inline
  and keep the final report concise.
- Use Codex shell execution to write and run Python verification scripts. Do not
  rely on mental arithmetic for numerical claims.
- When the upstream prompt refers to Claude tools such as `Read`, `Write`,
  `Edit`, `Bash`, `Glob`, or `Grep`, use the equivalent Codex file, shell, and
  search tools.
- Preserve the upstream output conventions, including `outcome`,
  precondition checks, script paths, and executable verification evidence.

## Invocation examples

```text
Use find-counterexample on Theorem 3 with this statement and proof.
Try to break Lemma 4; write verification scripts under proofreader-reports/2026-07-12-14-32/counterexamples.
Run a counterexample hunt for this audit finding in adversarial mode.
```
