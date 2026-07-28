---
name: context-doctor
description: Audit explicitly named durable-context surfaces and propose safe rightsizing. Use for “rightsize”, “context audit”, “slim CLAUDE.md”, “skill bloat”, or “conflicting instructions”.
---

# Context Doctor

Audit skills, `CLAUDE.md`/`AGENTS.md`, and rules files for conflicts and unnecessary
context. Produce evidence-backed proposals only; never modify a target surface.

## Inputs and output

- Require the invoker to provide an explicit list of target files. Do not discover,
  infer, or expand the surface set.
- Require a writable report destination and preserve each target as read-only.
- Read [the then→now rubric](references/then-now-rubric.md) and use
  [the report template](references/report-template.md).
- Cite every finding as `path:line`; label an unverified inference as such.

## Procedure

### 1. Inventory

List each supplied surface, its role, line count, and any nearby instructions that
govern the audit. Confirm the list with the invoker when a target or authority is
ambiguous. Never guess at system-prompt content that was not supplied.

### 2. Scan for conflicts

Compare instructions across the supplied system-prompt material, skills, and repo
Markdown. Report only genuine contradictory pairs, such as “document as appropriate”
versus “never add comments.” Include both exact `file:line` citations, a short
explanation of the collision, and no invented resolution.

### 3. Score then→now

Score every surface against all six rubric rules. For each rule mark `violation found`,
`clean`, or `n/a`, with supporting citations. Separate a factual finding from a
judgment about whether a proposed simplification is appropriate.

### 4. Check progressive disclosure

Flag monolithic material that belongs in a slim entry point plus a `references/` tree.
Flag detail loaded upfront that should be deferred until a relevant task. Keep
high-importance operational constraints explicit when deferral would weaken them.

### 5. Draft slim diffs

For each surface, give a minimal unified diff proposal and explain the intended
reduction. Diffs are PROPOSED only: never auto-apply, overwrite, or otherwise alter
the targets. Leave adoption to the designated human reviewer.

## Protected classes — hard rail

Never propose removing (a) safety/destructive-action rails (e.g. destructive-git guards,
unscoped-SQL bans, secrets/capability/untrusted-input separation), (b) data-sovereignty/PII/client rules, (c) auth/permission
gates, or (d) verification discipline rules. Propose changes to
style/process bloat only. The 80% cut was validated on Anthropic's coding evals, not
on a fleet with client data.

### 6. Report

Emit the completed template: a scorecard table, conflict pairs with citations, and a
prioritized fix list. Set **Protected items touched** to `none`; if a proposed change
would touch one, omit it and explain why. Auto-memory conveniences never replace a
durable explicit log (for example a team notebook, ticket system, or equivalent
durable record). Cite the public Anthropic origin only as background:
https://claude.com/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models
