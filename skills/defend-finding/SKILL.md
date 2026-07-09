---
name: defend-finding
description: Codex adapter for the author-side defense agent. Use when an audit finding needs the strongest legitimate defense before arbitration, especially as part of stress-test-defense.
version: 0.1.0
---

# Skill: Defend Finding

This is the Codex entry point for the agent prompt documented in
[`agents/defend-finding.md`](../../agents/defend-finding.md).

Before acting, read that agent file completely and follow its process.

## Codex adaptation

- If Codex subagent or fresh-context tooling is available, run this role in a fresh
  context. If not, run it inline and mark the result `independence: degraded` when
  it is used in a defender/arbiter chain.
- When the upstream prompt refers to Claude tools such as `Read`, `Grep`, `Glob`,
  or `WebFetch`, use the equivalent Codex file, search, and web access tools.
- Ask the user for explicit permission before fetching any referenced material,
  exactly as the upstream prompt requires.
- Return only the final defense Markdown to the caller.

## Invocation examples

```text
Use defend-finding on this audit of Theorem 3.
Defend the paper against this counterexample report.
Run the strongest legitimate author-side defense for this finding.
```
