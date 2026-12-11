---
name: self-eval-loop
description: For skills producing substantial output, use a two-agent pattern where one agent produces and a second agent with fresh context grades against pass/fail criteria
scope: portable
depends_on:
  - .claude/rules/parallel-first.md
  - .claude/rules/anti-rationalization.md
depended_by:
  - CLAUDE.md
  - .claude/README.md
  - .claude/rules/parallel-first.md
  - .claude/rules/sandbox-diagnosis.md
  - .claude/rules/goal-contracts.md
  - .claude/skills/bossman-mode/SKILL.md
---

## Self-eval loop

For skills producing substantial output, use a two-agent pattern. A second agent with fresh context grades the output against pass/fail criteria. This is more reliable than single-shot self-review because fresh context removes "I wrote it so it must be good" bias.

This is the maker/checker split: the model that produced the output must never be the one that signs off on it, because a model grading its own work just agrees with itself. The checking signal has to come from somewhere the maker does not control, a different agent, a test, a grep, a count.

### The pattern

1. First agent produces the output (doc, analysis, multi-file change)
2. Second agent with fresh context receives only the output and the pass/fail criteria
3. Second agent grades each criterion as pass or fail with a one-line justification
4. If any criterion fails, a fixer repairs it and a mechanical check confirms the repair. No second grader: one grading pass per deliverable

### When to apply

- Docs, proposals, or strategy documents with 3+ sections
- Multi-file system changes (new skills, rule rewrites, architecture changes)
- Any output that will be reviewed by someone else
- Bossman-mode judge step (already uses this pattern)

### When NOT to apply

- Quick edits, single-file patches, or formatting fixes
- Meeting notes and checklists (capture tasks, not judgment)
- When the user explicitly says "skip review" or "good enough"
- When time constraint makes iteration impractical (user waiting, urgent fix)

### Context isolation matters

The second agent must start with a clean context window. Do not pass the first agent's reasoning, draft history, or conversation context. The grading agent receives:

1. The final output (file paths or inline content)
2. The pass/fail criteria (a numbered checklist)
3. Nothing else

This isolation is what makes the pattern work. A self-reviewer that inherits the author's context inherits the author's blind spots.

### Two verification modes: scripted checker and unscripted adversary

The grading agent above is a scripted checker. It runs the output against a fixed pass/fail checklist and owns the accept or reject call. That is the right default, and it has a blind spot: it only tests what the checklist names, so a failure nobody wrote a criterion for slips through. A fluent-but-wrong answer, a bad-input crash, an odd-sequence corruption, all pass a green checklist.

The second mode is an unscripted adversary. Instead of grading against known criteria, it uses the running output in hostile ways the checklist never imagined: malformed and boundary input, out-of-order operations, edge cases, and for a question-answering system, queries engineered to draw a confident wrong answer. It over-reports on purpose, because a false alarm is cheap and a missed defect is not. Critically, the finder is never the closer: the adversary files findings, it does not fix, triage, or close them. A separate role verifies and closes, the same maker-cannot-sign-off split that governs the scripted checker.

When each applies:
- Always run the scripted checker for substantial output. It is the accept or reject gate.
- Add an adversary when the output is runnable and a plausible-but-wrong result is worse than an obvious failure. A search or question-answering system is the clear case: a confident wrong answer is more dangerous than a crash, so the cite-or-refuse gate needs an adversary throwing hostile queries at it before it is trusted.

Adversary findings land in a shared-ledger file, not scattered across agent outputs. Each state has a single writer, judgment states carry a reason, and every transition appends a history line, so the finder-is-not-closer rule holds by construction. The full convention is the "Shared-ledger coordination" subsection in `.claude/skills/bossman-mode/SKILL.md`. Source: an autonomous multi-agent build harness that pairs a scripted qa role with a separate unscripted adversary.

### Three-state permissions

Allow:
- Dispatch a grading agent for any substantial output without asking
- Fix failed criteria without asking, and confirm each fix with a mechanical check

Ask:
- Before a second grading pass on one deliverable (if a fix and its mechanical check have not resolved a failing criterion, the criterion itself may be wrong)

Deny:
- Never skip the grading step for substantial output in bossman mode
- Never pass conversation history to the grading agent

The test: did my substantial output get graded by a fresh-context agent, or did I only self-review in the same context?
