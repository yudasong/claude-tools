# my-tools — Claude Code marketplace

Personal Claude Code plugin marketplace. Ships one plugin:

- **codex-review (v2)** — a research-grade agentic review loop. Claude Code has
  OpenAI's Codex review the current diff as an independent read-only reviewer,
  then the two agents hold a genuine multi-turn dialogue: Codex issues
  severity-tiered, evidence-backed findings; Claude fixes them or pushes back
  with technical reasoning; Codex verifies fixes in the updated diff, concedes,
  counters with new evidence, or declares a stalemate. Unresolved disagreements
  are escalated to you — the human is the tiebreaker.

## Design principles

- **Strict but constructive reviewer.** The reviewer charter
  (`reviewer-prompt.md`) requires evidence and exact file:line citations for
  every finding, bans style nits and severity inflation, requires a concrete
  suggested fix for every serious finding, and treats conceding a point as a
  successful outcome — not a loss.
- **Severity tiers gate the loop.** CRITICAL (invalidates results: data
  leakage, wrong metric, silent numerical corruption) and MAJOR (real bugs,
  reproducibility hazards) must be resolved or explicitly disputed. MINOR and
  SUGGESTION never block approval.
- **Real dialogue, not stateless re-review.** Passes 2+ use
  `codex exec resume --last`, so the reviewer keeps its context and responds to
  Claude's specific reasoning by finding ID (RESOLVED / INSUFFICIENT /
  CONCEDED / STALEMATE).
- **Research checklist built in.** The reviewer actively hunts data leakage,
  seed/determinism gaps, indexing and broadcasting bugs, silent NaN handling,
  statistical validity problems, config/code mismatches, and reproducibility
  hazards.
- **Bounded and honest termination.** Max 5 passes; two INSUFFICIENTs on the
  same item = stalemate; only-stalemates-remaining ends the loop with both
  positions reported fairly to you.

## One-time setup

Push this directory to a git repo, e.g. `github.com/you/claude-tools`.

## Per-server install (inside Claude Code)

```
/plugin marketplace add you/claude-tools
/plugin install codex-review@my-tools
```

Then `/reload-plugins` (or restart). Pin with `you/claude-tools#v2.0.0` to
control updates.

Server requirements: Codex CLI installed and authenticated non-interactively
(`codex login` on the box, or `OPENAI_API_KEY` exported); changes in a git repo.

## Using it

Say it in the prompt:

- "run the codex review loop on my changes"
- "have codex review this rigorously before I commit"
- "get a second opinion from codex on the diff against main"

Or invoke directly: `/codex-review:codex-review`

Useful prompt-level overrides (no config needed — just say it):

- "…review against main, allow up to 8 passes"
- "…use high reasoning effort" (adds `-c model_reasoning_effort=high`)
- "…focus especially on the data pipeline"

## What you get back

A short decision log: every CRITICAL/MAJOR finding and how it resolved
(fixed / conceded by reviewer / stalemate), stalemates with both positions
stated fairly for you to adjudicate, plus deferred minor items.

## Optional: always-on variant

The skill is prompt-triggered by design. If you want Codex to review every
Claude Code turn automatically, add a `hooks/hooks.json` with a `Stop` hook to
the plugin and register it in `plugin.json` under `components.hooks`. For a
blocking loop, have the hook script emit
`{"decision":"block","reason":"<codex findings>"}` when issues are found;
Claude Code caps consecutive Stop-blocks (8 by default, tunable via
`CLAUDE_CODE_STOP_HOOK_BLOCK_CAP`). For research work the prompt-triggered
skill is usually better: reviews land when a unit of work is done, not on
every intermediate turn.
