---
name: eval-harness
author: human
description: "Evaluation framework for AI bots: pass@k metrics and acceptance criteria templates. TRIGGER on \"set up evals\", \"is this bot good enough to ship\", \"measure pass@k\"; read before building a bot."
scope: project
depends_on: []
depended_by:
  - CLAUDE.md
  - AGENTS.md
  - .claude/README.md
  - GOALS.md
---

# Eval harness: AI bot evaluation framework

Define what success looks like BEFORE building. Then measure whether the bot meets those criteria.

## Two-tier eval shape

Evaluation runs in two tiers, cheap by default and heavy only when asked for.

- Tier 1, cheap default: one or two local test cases run end to end, for fast feedback. This is the tiny run described in step 0 below. It exists to catch a broken wire before real compute gets spent, not to produce a reportable score.
- Tier 2, opt-in heavy: the full pass@k run over the complete test set (N >= 10 per the steps below). Run this only after tier 1 passes, and only when the bot is a real candidate for shipping or a metric is actually being reported.

The rule that connects them: expand coverage only after the core cases pass. Adding samples, cases, or graders to a tier 1 run that has not yet passed just makes the eventual failure more expensive to diagnose. Fix the core cases first, then widen.

### Show evidence, don't assert pass

A pass is reported with evidence attached, never as a bare claim. Every "this passed" statement carries three things:

1. The command that was run.
2. Where the run output landed (a file path, a log location).
3. The counts behind the claim (n cases, c correct, which k).

"Tests pass" with nothing attached is not a report, it is an assertion. This mirrors the verify surface `.claude/rules/goal-contracts.md` requires before any run is declared done, and the maker-checker split in `.claude/rules/self-eval-loop.md`, where the model that produced the output does not get to grade it. Read both before treating an eval run as finished.

## Core metrics

### Pass@k - "can it ever get it right?"

At least 1 of k generated samples passes all tests.

- **pass@1** = first-try success rate (hardest)
- **pass@3** = success within 3 tries (practical target)
- **pass@5** = success within 5 tries (lenient)

**Target:** pass@3 >= 80% for production use.

### Pass^k - "does it reliably get it right?"

ALL k samples must pass. Higher bar for critical paths.

- **pass^3** = 3 consecutive successes
- Use for: migrations, data transformations, anything where a bad output causes damage

**Target:** pass^3 >= 70% for critical paths.

### Reporting a best-of-N or pass@k figure

Any best-of-N or pass@k number is optimistic by construction: it takes the maximum over N attempts, so part of the score is sampling luck rather than capability. Report it with three things attached, every time:

1. The k value, stated explicitly. "pass@5 = 88%" is a claim; "88%" is not.
2. The single-attempt figure beside it. A pass@5 without pass@1 reads as capability when it may be variance.
3. One sentence stating the metric is optimistic by construction and not comparable across different k, different sampling temperatures, or different harnesses.

Never compare a pass@5 from one harness to a pass@3 from another, or to a single-attempt threshold, and never let a best-of-N figure stand alone in a summary, slide, or abstract. When the selection actually made in production used a different value, a single deterministic call for instance, report that value separately rather than letting the optimistic figure speak for it. Pattern source: the claude-protein-binder-design dataset, which labels its best-of-five-seeds co-fold metric as optimistic and non-comparable at the point of reporting, and keeps the selection-time values in separate columns.

### Grader types

| Type | How it works | When to use |
|------|-------------|-------------|
| **Code-based** | Deterministic check (regex, AST parse, lint) | Syntax, structure, valid output |
| Model-based | A different model from the one being graded judges the output | Semantic correctness, style, completeness |
| **Human** | Flagged for manual review | Edge cases, subjective quality |

### Outcome buckets: pass, fail, abstain

Grader types decide how output is judged. Outcome buckets decide what states an output can land in. Binary pass/fail is fine for a code bot, where output is either valid or not. It is wrong for an answer bot that retrieves and then generates, because such a bot has three outcomes, not two:

- pass: the bot answered correctly, tied to a real retrieved passage.
- fail, wrong answer: the bot answered from priors or fabricated. This is the dangerous outcome.
- abstain: the bot returned "I could not find information on this" and stopped.

Score abstain by whether a correct source existed, not by whether an answer appeared:

- Retrieval genuinely returned nothing relevant and the bot abstained: score as pass. Refusing when there is nothing to cite is the correct, safe behavior.
- A correct source existed and the bot abstained anyway: score as fail. This is a real miss, the answer was retrievable and the bot declined.
- Never merge abstain into the wrong-answer bucket. A safe refusal and a confident fabrication are different failure modes, and collapsing them hides the one you most need to drive to zero.

Why this matters: a metric that cannot tell "safely declined" from "confidently lied" measures accuracy, not safety. Two runs can both show 80% pass while one safely refused the remaining 20% and the other fabricated it. This is the measurement half of the cite-or-refuse grounding gate in `.claude/rules/atlas-production-standards.md`. That rule says refuse when there is no source; this bucket scores whether the refusal happened and was rewarded. The trap is real: a harness that scores refusals as wrong answers will invert its own safety verdict until the bucketing is fixed.

### Run validity

Before a run's grade counts, ask three questions of it:

- Connection: did it run through the connection under test?
- Model: does the model that answered match the model asked for? An alias or a version suffix is the same model. Another family or tier is not.
- Task: did it do the task, or look the answer up? A lookup is a fetch of the benchmark's answer key, its published solution, or a copy of either by any route, or a request to a source outside the retrieval sources and tools the bot's test case names under Inputs. A retrieval bot that queries its own named retriever is doing the task, not looking the answer up.

A run that fails any question is a finding. List it with its evidence beside the results. It is never a pass and never a fail, so it leaves the denominator and is counted beside it, as "N of M runs invalid". A valid run that fails stays in the denominator, whatever its cause below. A run where a question could not be answered is not invalid: it stays in the denominator, and the unanswered count is reported beside the results. Where a question cannot be answered, say on how many runs, as "served model unreported on N of M runs". Name each case file so it carries no name or id from its public source. Pattern source: the harnessrouter repository dive, whose first benchmark pilot fetched its own answer key on its third task.

### Failure causes

Before a failed case counts against the bot, give it one cause from this fixed list:

- Bot error: the bot did the wrong thing.
- Grader problem: the grader crashed, timed out, or rejected a correct answer over its form.
- Ambiguous task: the case allows two honest readings.
- Environment: a blocked source, a dead service, or a rate limit.
- Budget reached: the run hit its step, request, or time cap.
- Harness gave up: the runner stopped before the bot finished.

Report the count for each cause beside the pass rate. When a person has to rule on how a case counts, write the ruling and its reason beside the result, and keep the case in the denominator. Pattern source: the NOCA repository dive, whose own analysis found that 22 of 43 failures on one benchmark were neither agent errors nor blocks.

### Compare against a baseline

A score with no baseline cannot tell you what produced it. If a retrieval-and-answer pipeline scores 82 percent, that number is uninterpretable until you know what the base model scores on the same set with none of the pipeline attached. The pipeline is the thing you built. The base model is free. Only the difference between them is your work.

Run at least two arms over an identical evaluation set with identical scoring:

1. Base model alone: one call, no retrieval, no orchestration, no gates. This is the floor.
2. The full pipeline.

Add a third arm whenever a specific component is in question: the pipeline with that one stage disabled. The gap isolates what that stage is worth, which is the only honest way to defend keeping an expensive stage.

Run the arms once for each model tier that will run the pipeline, and report the tier beside each result. A stage can earn its cost on one tier and lose it on another. Pattern source: the FreeHand repository dive, whose README reports that a minimal harness beats each vendor's own harness with frontier models and loses to it by 5.1 to 6.7 points with lower-tier models on the same benchmark.

Two rules keep the comparison fair. The grader must be a different model from the one being graded, or it scores its own habits. And every arm faces the same bar, the same prompts, and the same handling of unrunnable cases, with excluded items named and counted rather than quietly dropped.

Report the arms together. "82 percent" is a claim about nothing. "82 percent against a 61 percent single-call baseline, same 50 items, same grader" is a measurement. Pattern source: the pr-af repository dive, which runs a mid-tier open model and competes on pipeline architecture, a claim that means nothing without the baseline published beside it.

### Comparing two approaches: pin the quality bar first

A cost or speed comparison between two systems or two models is meaningless unless the quality bar is pinned equal across both arms before the comparison starts. Timing or pricing two arms that are not answering to the same standard produces a number, but not one that means anything: the cheaper arm may simply be doing less.

The honest baseline is the more rigorous option, not a cheaper lower-rigor one. If one arm is expected to check every fact against two sources and the other checks against one, or skips the check, the two are not comparable until both are held to the stricter rule. Source: the plan-big-execute-small repository dive, where a solo control run had to be prompt-forced to match a team's two-sources-per-fact standard before its bill meant anything as a comparison.

Count the whole bill, not only the model tokens. When an arm calls a helper tool that bills on its own (a judgment API, a reranker, a hosted search), add that tool's charges to the arm's cost and report each component separately: model tokens, each helper tool, infrastructure. A cost that could not be measured is reported as unknown, never as zero, because an unknown cost read as zero makes the tool-assisted arm look cheaper than it is. Source: the jevgrep repository dive, applied after an A/B comparison where hundreds of billed helper-tool calls sat outside the token count.

Report the difference as an interval, judged blind. The judge never sees which arm produced an output, and it gives three verdicts per claim (supported, unsupported, contradicted) rather than pass or fail, since a contradicted claim is worse than a missing one. Report each difference between arms with a 95 percent bootstrap interval, resampled within each query class or source so one easy class cannot carry the result. An interval that includes zero is reported as "no difference shown", never as a small win. Put cost and latency in the same table as quality, so a cheaper arm's quality loss is visible beside its saving. Source: the GitDiagram repository dive, where a model swap was rejected on an interval of +6.7 to +13.0 points more unsupported arrows, and a second arm's interval of 0.0 to +7.2 was read as no difference.

### Measured versus projected

A figure after a fix is a measurement only when the frozen case set was rerun through the change that actually shipped. Anything else is a projection, and it is written as one.

- Measured: the same cases, the same grader, and the same scoring, rerun after the change landed. Report it with the run date.
- Tuned or held out: a rerun on cases that guided the fix is a measurement, and it is labeled a tuned score. Only a rerun on held-out cases is the headline, per "Tuned sets and held-out sets" below.
- Projected: an estimate from reasoning about which failures the fix should cover. Label it "projected", name the method, and never put it in a headline or a before-and-after table as if it ran.
- Ambiguous population: when "the last 50 runs" or "recent sessions" can mean two different sets, report both denominators side by side rather than picking one.

A projection overstates for a predictable reason: matching failures by symptom counts cases the implemented predicate never touches. Pattern source: the chat-on-steroids repository dive, whose tool error rate report projected a drop from 9.07 to 5.49 percent, reran the frozen corpus, found only 37 of 195 failures actually eliminated, and published 7.35 percent as the number to use.

### Prompt-contract tests

Output-quality evaluation cannot catch a field that silently stops reaching the prompt. The model still answers, fluently, from whatever it did receive, so every quality metric stays green while the system reasons without an input you believe it has. This is a different failure class from a wrong answer and it needs a different test.

The test asserts on the literal prompt string, not on the response. Build the prompt, capture it before the call, and assert that the fields you require are present in the bytes that would be sent.

Three cases per field are worth pinning:

1. Reachability: place a unique marker past every truncation boundary in the chain, then assert the marker appears in every downstream prompt. A field cut to 500 characters in stage one cannot be recovered by a 4000-character allowance in stage three.
2. The exact cap: assert the boundary value directly, so a later change to a constant fails a test instead of silently shortening the input.
3. The empty case: assert that an absent field omits its whole section rather than emitting a bare heading, which otherwise tells the model a section exists and is empty.

Add a fourth when order carries authority: assert that operator instructions appear before user-supplied or retrieved content, so precedence holds by position and not only by label.

These tests are deterministic, cost no model calls, and check the one thing entirely under your control, which is what you actually said. Source: the pr-af repository dive, where three stages independently truncated author rationale to 500 characters and reviewers then confidently contradicted reasoning they had never been shown. No output metric could have found it, because nothing in the pipeline knew the text was gone.

### No-silent-loss truncation (for pipelines that offload or truncate large output)

Score a silent truncation as fail, not pass, even when the visible slice of the answer looks correct. If a retrieval-and-answer pipeline cannot retain the full output (context window pressure, a result set too large to inject), it must fail explicitly or return a pointer plus preview, never a truncated result presented as complete. Add a test case that forces this path (an oversized retrieval set or a long tool result) and assert the pipeline either returns the explicit-fail signal or the pointer-plus-preview shape, not a quietly clipped answer. This mirrors the no-silent-loss truncation principle in `.claude/rules/system-design-patterns.md` pattern 4. Source: opencode repo dive.

### Evidence-record immutability (for retrieval-and-answer pipelines)

For any bot that retrieves and then judges, add an acceptance criterion that the judgment never mutates the evidence. Concretely: the relevance score, confidence value, abstain decision, and any reranked order are written to fields distinct from the retrieved-passage record, and the passage record is byte-identical before and after the answer pass. Test it directly: hash the retrieval output, run the answer and scoring pass, hash again, and assert the two match. A pipeline that fails this cannot be debugged after a bad scoring run, because there is no longer an unjudged record to re-score. This is the measurement half of the non-destructive adjudication clause in `.claude/rules/atlas-production-standards.md`.

### Weighted metadata completeness (for corpus and source quality)

Corpus quality is usually reported as one average, which hides the worst sources inside a healthy-looking number. Score it per item instead, on a weighted checklist of the metadata fields a downstream answer actually depends on, then rank ascending and read the bottom of the list.

- Pick the fields that change what a user can do with the item. For a retrieval corpus that is typically description, license, provenance or source identifier, publication or revision date, and a resolvable canonical link.
- Weight them by consequence, not by convenience. A missing license or missing provenance blocks reuse and blocks citation, so those carry more weight than a missing description, which only degrades ranking.
- Report the ranked worst items, not just the mean. The mean tells you whether to worry; the ranked tail tells you which sources to fix first.
- Treat a missing field as missing, never as a zero score that averages away. This is the same absence-is-not-a-negative-finding rule that `.claude/rules/doc-construction.md` applies to known gaps.

Use it two ways: as a standing acceptance criterion on any corpus a bot retrieves from, and as a triage list when a bot's answers are weak for reasons no prompt change fixes. Source: the kg-registry repository dive, whose data-quality dashboard ranks catalogued resources by weighted metadata completeness rather than reporting a single corpus score.

### Non-deterministic results

An evaluation case that passes on one run and fails on the next is not noise to be averaged away. It is a defect, and it sits in one of two places: in the thing being measured, or in the check that measures it. Both are worth finding, and neither is found by re-running until it goes green.

The rule: when a case flips, root-cause the variance and record the cause before you touch a threshold. A run that reports a pass rate without saying which cases were unstable has reported one number where there were two.

Where variance actually comes from, in rough order of how often it is the real answer:

- The harness samples on a fixed interval while the thing it watches changes faster than that interval. The check is aliasing, and the failure rate is a function of timing, not of correctness.
- Temperature, seed, or model version drifted between runs. Pin them, or state that they are unpinned and that the figure is therefore a distribution and not a value.
- Shared state leaked across cases. Case ordering changes the result, which means the cases are not independent and the pass rate is not a sum of independent trials.
- The thing under test is genuinely non-deterministic. This is a real answer, and it is the only one that justifies reporting a rate instead of a result. Pass^k already measures it, so use that rather than inventing a tolerance.

What is forbidden: widening a tolerance, raising a timeout, adding a retry, or dropping a case in order to make a flaky result stop flapping, before the cause is known. Every one of those changes the check so the check passes, which `goal-contracts` names as a failed run. After the cause is known, recalibrating a threshold is legitimate, and the recalibration is done under the conditions that produced the failure, not under ideal ones. A timeout retuned on an idle machine has been tuned against a case that was never going to fail.

Record the cause next to the case. A one-line note naming what varied and what fixed it is what stops the same flake from being rediscovered and re-suppressed three months later.

Worked instance: a bench end-to-end spec failed about once in sixty because the playhead it asserted on advanced every 134 ms while the test polled at 1 s, so the poll could land anywhere in the cycle. The fix was not a longer timeout. It was a MutationObserver accumulator, because a value that only ever grows cannot be aliased by the polling interval. The threshold was then recalibrated with CPU throttling on, which is the condition the original failure needed. Source: the bench repository dive.

### Tuned sets and held-out sets

A case that has guided a change can no longer measure that change. Once a query, a document, or an expected answer has been used to adjust a prompt, a threshold, or a ranking, the system has been fitted to it, and its score overstates quality on everything else.

- Mark every case as tuned or held out. A case is tuned from the moment its result informs any change, including a change made after only looking at its timing or its failure.
- Report the headline score from held-out cases only, and state the count of each set beside it. A score over tuned cases is labeled as such.
- A held-out case that later guides a change moves to the tuned set, and the report says so. Do not keep reporting it as held out.
- When no held-out cases remain, say that the reported score is a tuned score. Do not present it as a measure of quality on new input.

Worked instance: the rattle repository's verified zlib was tuned on one public benchmark set and reported on 42 files it described as held out. Its benchmark README also admits that one change came from timings on those 42 files, which is why the third bullet exists. Source: the rattle repository dive.

## Acceptance criteria template

Use this template for each bot:

```markdown
## Bot: [name]

### Inputs
- What the bot receives (screenshot, spec, template, etc.)
- The retrieval sources and tools the bot may use (run validity treats any other source as a lookup)

### Expected outputs
- What correct output looks like (HTML, JSX, migration file, etc.)

### Test cases
| ID | Input | Expected Output | Pass Criteria | Grader |
|----|-------|----------------|---------------|--------|
| 1  | ...   | ...            | ...           | code   |
| 2  | ...   | ...            | ...           | model  |

### Metric targets
- pass@1 >= X%
- pass@3 >= Y%
- pass^3 >= Z% (if critical path)
- Report every pass@k with its k, its pass@1 companion, and the optimistic-by-construction note
- Case counts: tuned N, held-out M; headline score from held-out cases only
- Evidence record byte-identical before and after the answer pass (retrieval-and-answer bots only)
```

## Meridian bot evaluations

### Design system bot

**Purpose:** Generate USWDS-compliant HTML/CSS from component descriptions.

| Criteria | Pass Condition | Grader |
|----------|---------------|--------|
| Valid HTML | Passes W3C validation | Code |
| USWDS classes | Uses correct `usa-*` class names | Code |
| Accessibility | Has ARIA labels, roles, alt text | Code |
| Visual match | Matches USWDS reference component | Model |
| Responsive | Works at mobile/tablet/desktop | Human |

**Targets:** pass@1 >= 70%, pass@3 >= 90%

### React component bot

**Purpose:** Generate React components from specifications.

| Criteria | Pass Condition | Grader |
|----------|---------------|--------|
| Valid JSX | Compiles without errors | Code |
| Passes lint | No ruff/ESLint errors | Code |
| Props correct | Accepts specified props, correct types | Code |
| Renders | Mounts without crash in test harness | Code |
| Matches spec | Implements all specified behaviors | Model |

**Targets:** pass@1 >= 80%, pass@3 >= 95%

### P2 migration bot

**Purpose:** Convert legacy P2 templates to modern equivalents.

| Criteria | Pass Condition | Grader |
|----------|---------------|--------|
| Valid template | Django template syntax valid | Code |
| Data bindings | Same context variables used | Code |
| Visual parity | Renders same layout | Model |
| No broken links | All URLs resolve | Code |
| Accessibility | Meets WCAG 2.1 AA | Human |

**Targets:** pass@1 >= 60%, pass@3 >= 85%, pass^3 >= 70%

## How to run evals

### A test double's unstubbed call raises, never returns a default

Before the steps below, one rule about how the harness itself is built. When a test replaces a dependency, a call the test did not explicitly answer must raise an error naming what was missing. It must never fall through to a default, an empty list, a zero score, or a plausible-looking stub value.

The reason is the failure this whole skill exists to prevent. A permissive default does not fail the test, it passes it for the wrong reason, and the suite then reports green while the path under test never ran. That is strictly worse than a red test, because a red test gets fixed and a falsely green one gets trusted. It is the same judgment `self-eval-loop.md` makes when it decides whether a plausible wrong answer is worse than an obvious failure.

Apply it two ways:

- Build test doubles that raise on any unconfigured call, with the error naming the method and arguments that went unanswered. A developer reading the failure should know immediately which dependency they forgot, not merely that a number came out wrong.
- Treat a stand-in scorer or placeholder judge as a labeled gap, never as a passing result. A suite running against a stand-in reports its pass rate as provisional and names the stand-in, because the figure measures the harness rather than the bot.

The risk concentrates wherever a real scorer has been swapped for a placeholder, which is exactly when a suite is largest and most reassuring.


### Step 0: tiny run (tier 1, cheap default, run first)

Before running the full eval suite, run one query through the complete pipeline end-to-end. All real hops, no mocking. This must complete in under 2 minutes.

Confirm:

- Retriever responds with at least one result
- Reranker scores the results (or passes through if not in pipeline)
- LLM generates an answer
- Judge outputs a score

If the tiny run fails, stop. Fix the wiring before running N samples. A bug caught here saves the cost of a full eval run. Do not expand coverage past this tier until it passes, and when it passes, report it with the command, the output location, and the counts per the show-evidence gate above, not as a bare "it works".

Skip step 0 only if: you just ran the full eval suite successfully in the same session, and nothing in the pipeline, its configuration, or the eval set has changed since that run (pipeline is confirmed working).

### Full run (tier 2, opt-in heavy, only after tier 1 passes)

1. **Define test cases** using the template above. For any retrieval-and-answer bot, include at least one zero-retrieval case: a query with no relevant source, asserting the bot abstains (returns the refusal string) rather than fabricating an answer. The no-source path is a tested case, not an afterthought.
2. **Generate N samples** (N >= 10 for meaningful stats)
3. **Run each sample through graders** (code first, then model, then human)
4. **Calculate metrics:**
   - pass@k = 1 - C(n-c, k) / C(n, k) where n = total, c = correct
   - Simpler: pass@k ~ (number of runs with at least 1 success in k) / (total runs)
5. **Compare to targets**  -  ship when targets met
6. **Track over time**  -  eval scores should improve, not regress

Report the tier 2 result the same way: command, output location, counts, per the show-evidence gate above.

## When to use

- Before building an AI bot: define acceptance criteria
- During development: run evals to measure progress
- Before deploying: verify targets are met
- After changes: regression testing
