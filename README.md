# context-doctor

An audit skill for agent harnesses (Claude Code, Grok Build, or compatible skill
systems): rightsize durable context — skills, `CLAUDE.md`/`AGENTS.md`, rules files —
for current-generation models without deleting the rules that keep you safe.

## What it does

Given an **explicit** list of context surfaces, it:

1. Inventories each surface (role, size, governing instructions).
2. Finds genuinely contradictory instruction pairs, with `file:line` citations.
3. Scores each surface against a six-rule then→now rubric distilled from public
   Anthropic context-engineering guidance.
4. Flags monolithic content that should split into a slim entry point + `references/` tree.
5. Emits **PROPOSED** diffs only — it never edits your files.

## The hard rail

It will never propose removing safety rails, data-sovereignty/PII rules, authorization
gates, or verification discipline. Model-generation prompt cuts were validated on
vendor coding evals — not on your production surface. Style and process bloat only.

## Install

### Claude Code — project or user skills directory

Copy this repository into a skills tree so `SKILL.md` sits at the skill root:

```bash
# Project-local (recommended for team repos)
cp -R . /path/to/your-project/.claude/skills/context-doctor/

# Or user-wide skills directory (Claude Code convention)
cp -R . ~/.claude/skills/context-doctor/
```

Then start a Claude Code session in the project (or any session that loads user skills)
and invoke the skill by name with an explicit surface list and report destination.

### Claude Code — marketplace plugin (after this pack is listed)

When the skill is published to a Claude Code marketplace, install via the plugin
commands (shape verified against public marketplace packs such as
`freshtechbro/claudedesignskills`):

```text
/plugin marketplace add <owner>/<repo>
/plugin install context-doctor
```

Replace `<owner>/<repo>` with the published marketplace repository.

### claude.ai — zip upload

Pack so **`SKILL.md` is at the zip root** (not nested under an extra folder), including
the `references/` directory:

```bash
cd /path/to/context-doctor   # directory that contains SKILL.md
zip -r context-doctor.zip SKILL.md references LICENSE README.md CHANGELOG.md
```

Then on [claude.ai](https://claude.ai): **Settings → Features → Skills → Upload skill**
and select `context-doctor.zip`.

### Grok Build / other skill systems

Place the same directory tree where that harness loads skills (directory name
`context-doctor`, `SKILL.md` + one-level `references/`). Invocation conventions vary by
harness; the procedure and hard rail are harness-neutral.

## Usage

### Sample invocation

```text
/context-doctor
Audit these surfaces only:
  - ./skills/deploy-helper/SKILL.md
  - ./AGENTS.md
Report destination: ./tmp/context-doctor-report.md
Do not modify any target files.
```

Requirements for every run:

- **Explicit surface list** — no auto-discovery of extra files.
- **Writable report path** — targets stay read-only.
- **Human review** of any proposed diffs before applying them yourself.

### Sample report excerpt (synthetic)

Illustrative only — not measured against a public benchmark:

```markdown
## Conflicts (pairs+cites)

1. **Pinned account vs select-at-dispatch** —
   `skills/deploy-helper/SKILL.md:18` routes work as `` runner (account=prod) ``
   while `skills/deploy-helper/SKILL.md:94` says "never pin account labels at
   authoring time; select at dispatch." Following the table cell violates the law.

## Scorecard table

| Surface | Rubric rule | Status | Evidence |
|---|---|---|---|
| `skills/deploy-helper/SKILL.md` | Upfront → progressive disclosure | violation found | `:120-210` incident lore on every invoke |
| `skills/deploy-helper/SKILL.md` | Repetition → simple tool descriptions | violation found | account guidance at `:18`, `:70-75`, `:90-96` |
| `AGENTS.md` | Rules → judgement | clean | operational constraints only |

## Protected items touched

none

## Prioritized fix list

1. Align the routing table cell with the select-at-dispatch law (one-line conflict).
2. Move narrative incident lore to `references/failure-modes.md`; keep invariants inline.
```

## FAQ

### Will it delete my safety rules?

**No.** The hard rail forbids proposing removal of safety/destructive-action guards,
data-sovereignty/PII/client rules, auth/permission gates, or verification discipline.
If a change would touch a protected class, the skill omits it and says why. You still
apply any accepted diff yourself — the skill never auto-edits targets.

### Does it phone home?

**No.** The skill is Markdown procedure only: local file reads and a report write.
No telemetry, no network calls, no external APIs. The Anthropic blog URL in the skill
body is background citation text, not a runtime dependency.

### Which models does it work with?

The procedure is model-agnostic. It is written for skill-capable harnesses (Claude Code,
Grok Build, and similar systems that load `SKILL.md` packages). Use whatever model your
harness assigns to skill execution; quality of conflict detection scales with the model’s
ability to compare instructions and cite lines accurately.

## Provenance

Public rubric origin:
[Anthropic — The new rules of context engineering for Claude 5-generation models](https://claude.com/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models).

On an internal pilot, the procedure held end-to-end (explicit surfaces, `path:line`
citations, proposed-only diffs, protected-rail check) and surfaced a real instruction
conflict in a high-traffic skill on first use. That run was packaging proof only — not a
published benchmark.

## License

MIT. See [LICENSE](LICENSE).
