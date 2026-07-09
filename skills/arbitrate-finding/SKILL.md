---
name: arbitrate-finding
description: Codex adapter for the independent arbiter agent. Use after an audit and defense have both been produced to render a true-positive or false-positive verdict.
version: 0.1.0
---

# Skill: Arbitrate Finding

This is the Codex entry point for the agent prompt documented in
[`agents/arbitrate-finding.md`](../../agents/arbitrate-finding.md).

Before acting, read that agent file completely and follow its process.

## Codex adaptation

- If Codex subagent or fresh-context tooling is available, run this role in a fresh
  context that did not produce the audit or defense. If not, run inline and mark
  the result `independence: degraded`.
- When the upstream prompt refers to Claude tools such as `Read`, `Grep`, or
  `Glob`, use the equivalent Codex file and search tools.
- Read the paper independently before weighing the audit and defense.
- Pass only final Markdown outputs between roles; do not pass hidden reasoning or
  scratch work from the defender.

## Invocation examples

```text
Use arbitrate-finding on this audit and defense for Theorem 3.
Render an arbiter verdict for this finding.
Adjudicate whether the audit is a true positive or false positive.
```
