---
name: verify-restatement
description: Codex adapter for verifying that a paper's restated theorem or lemma faithfully matches the cited original source. Use when a proof audit depends on a restated prior result.
version: 0.1.0
---

# Skill: Verify Restatement

This is the Codex entry point for the agent prompt documented in
[`agents/verify-restatement.md`](../../agents/verify-restatement.md).

Before acting, read that agent file completely and follow its process.

## Codex adaptation

- If Codex subagent or fresh-context tooling is available, run this role in a fresh
  context. If not, run it inline and keep the final comparison report structured.
- When the upstream prompt refers to Claude tools such as `Read`, `Grep`, `Glob`,
  or `WebFetch`, use the equivalent Codex file, search, and web access tools.
- Ask the user for explicit permission before fetching cited material. If the user
  declines, return `not_verifiable` with `retrieval_declined: true`.
- Compare preconditions, conclusion strength, quantifier scope, definitions, and
  downstream impact exactly as the upstream agent prompt specifies.

## Invocation examples

```text
Use verify-restatement on this theorem and citation.
Check whether Theorem 1 restates Liu and Layland faithfully.
Verify the cited source before the downstream proof audit continues.
```
