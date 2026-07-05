---
name: codex-review
description: >-
  Use when the user wants OpenAI's Codex to review the current changes, run
  "the codex review loop", get an independent second-opinion code review, or
  rigorously verify research code (experiments, data pipelines, analysis)
  before committing. Triggers on phrases like "codex review", "have codex
  check this", "run the review loop", "get a second opinion on these changes",
  or "review my diff with codex".
---

# Codex review loop (research-grade)

Run OpenAI's Codex CLI as an independent, stateful reviewer of the current
changes, then iterate with it in a genuine dialogue: it reviews, you (Claude)
fix or push back with reasoning, it responds to your specific points, and the
loop continues until the work is approved, only stalemates remain, or the pass
limit is reached. Codex runs **read-only** — it critiques and can read the repo
to verify its claims, but only you edit code.

The reviewer's standing instructions (severity tiers, evidence rules,
research-specific checklist, response protocol) live in
`${CLAUDE_SKILL_DIR}/reviewer-prompt.md`. Read it before starting so you know
the format Codex will use.

## Preflight

- `command -v codex` — if missing, tell the user to install Codex
  (https://developers.openai.com/codex/cli) and stop.
- Codex must be authenticated non-interactively (`codex login` was run on this
  machine, or `OPENAI_API_KEY` is exported). If the first run fails with an
  auth error, surface it plainly and stop.
- Determine the diff scope. Default: uncommitted changes (`git diff HEAD`).
  Adjust to what the user asked: `main...HEAD` for a branch review, `HEAD~1`
  for the last commit, or specific paths. If the diff is empty, say so and stop.

Current uncommitted changes at a glance:

!`git diff --stat HEAD 2>/dev/null || echo "(not a git repo, or no changes)"`

## Pass 1 — initial review

```bash
git diff HEAD | codex exec --sandbox read-only \
  "$(cat "${CLAUDE_SKILL_DIR}/reviewer-prompt.md")

The diff to review is provided via stdin. You may read any repository file to
verify claims before making them."
```

(Substitute the diff range if scoped differently. Codex streams progress to
stderr and prints only the final review to stdout.)

Parse the structured output: VERDICT plus findings with IDs.

## Passes 2..N — dialogue (max 5 passes total)

Immediately continue the SAME reviewer session so it retains context:

```bash
codex exec --sandbox read-only resume --last \
  "Author response follows. For each of your findings, my disposition and
reasoning are given by ID. The updated diff is included at the end — verify
fixes against it rather than trusting my description.

C1: FIXED — <precisely what changed and why it resolves the issue>
M1: DISAGREE — <technical reasoning; cite code or references as needed>
m1: DEFERRED — <one-line reason; deferrals are for MINOR/SUGGESTION only>

--- UPDATED DIFF ---
<output of the same git diff command>"
```

Run `resume --last` immediately after the previous codex command so no other
Codex session on the machine can slip in between. (If you started Codex with
`--json` and captured a `thread_id`, prefer `codex exec resume <SESSION_ID>`.)

Rules for your side of the dialogue:

- **Address every CRITICAL and MAJOR finding** — either fix it or DISAGREE with
  substantive technical reasoning. Never silently ignore one.
- **Fix minimally.** Change exactly what the finding requires; do not refactor
  beyond it mid-review.
- **Disagree honestly, not reflexively.** If Codex is right, fix it. If it is
  wrong, say precisely why — cite the code path, the paper, the API contract.
  Do not cave to a finding you believe is incorrect just to end the loop, and
  do not dismiss a finding just because fixing it is work. You may also reply
  `CLARIFY — <question>` when a finding is ambiguous.
- **MINOR findings**: fix cheap ones opportunistically; defer the rest with a
  reason. **SUGGESTIONS**: adopt only if clearly beneficial; otherwise note
  them for the final report.

## Termination

Stop the loop when the first of these occurs:

1. **VERDICT: APPROVED** (possibly with open MINORs/SUGGESTIONs) — success.
2. **Only STALEMATEs remain** among CRITICAL/MAJOR items — stop and put the
   disputed items in front of the user; do not keep arguing.
3. **5 passes elapsed** — stop, report remaining open items and your honest
   assessment of each.
4. **Codex INSUFFICIENT-flags the same fix twice** — treat as a stalemate on
   that item; you and the reviewer disagree about what an adequate fix is.

## Final report to the user

Keep it tight. Include:

- Passes run and final verdict.
- A decision log: each CRITICAL/MAJOR finding → resolution
  (fixed / conceded by reviewer / stalemate), one line each.
- Stalemates, if any, with BOTH positions stated fairly — the user is the
  tiebreaker, so do not editorialize in your own favor.
- Deferred MINORs and unadopted SUGGESTIONs as a short list.
- Anything the review process itself revealed about the code that the user
  should know (e.g., "the reviewer confirmed the split logic is leak-free").

## Tuning (only if the user asks)

- Heavier scrutiny: add `-c model_reasoning_effort=high` or pin a model with
  `--model <name>` on the codex commands.
- More/fewer passes: the user can override the 5-pass cap in their prompt.
