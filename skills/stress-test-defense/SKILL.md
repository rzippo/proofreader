---
name: stress-test-defense
description: Codex adapter for stress-testing an audit finding with an author-side defense and an independent arbiter verdict. Use after an audit or counterexample report when the user wants to decide whether a finding is real.
version: 0.1.0
---

# Skill: Stress Test Defense

This is the Codex entry point for the Claude command documented in
[`commands/stress-test-defense.md`](../../commands/stress-test-defense.md).

Before acting, read that command file completely and follow its workflow. Treat the
user's natural-language request as the command arguments that the Claude version
called `$ARGUMENTS`.

## Codex adaptation

- Accept natural-language requests such as "Use stress-test-defense on Theorem 3
  mode=adversarial".
- Run `defend-finding` first, then `arbitrate-finding` second.
- Use Codex subagent or fresh-context tooling for each role if available. If not,
  run them sequentially inline and mark the output `independence: degraded`.
- Do not pass hidden reasoning from the defender to the arbiter. Pass only the
  defender's final Markdown output, plus the paper, audit, counterexample if any,
  and mode.

## Invocation examples

```text
Use stress-test-defense on Theorem 3 mode=adversarial
Stress-test this audit with no counterexample.
Run the defender and arbiter chain for the Lemma 4 finding.
```
