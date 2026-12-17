---
name: arena
description: "Spawn N parallel candidates at the same task, pick a base, graft the strongest parts of the losers into it. Use for /arena, 'arena this', or 'throw it in the arena'."
disable-model-invocation: true
user-invocable: true
---

# Arena

Several agents attempt the same task on their own. A judge from another provider scores the results. You pick a base and graft the best of the rest into it.

Track the phases as you go: Frame, Fan out, Judge, Pick, Graft, Verify.

## Frame

Every candidate gets the same prompt, so the prompt is the contract.

1. State the artifact each candidate produces.
2. Derive the rubric: 3-6 concrete, gradeable criteria for success on this task. The rubric is for the judge and for you. Candidates see only the task.
3. Pick the runners. If the user names models or a count, use those. Otherwise use three, one strong model from each of three providers, chosen the way the `council` skill chooses its delegates. Add runners when the user asks for more directions. Repeat one model when the work depends on generation more than judgment.
4. Give each candidate its own checkout so candidates cannot see or overwrite each other. A worktree starts from the last commit, without uncommitted edits. If the task depends on uncommitted work, save it as a patch outside the repo, untracked files included, and have each candidate apply it first.

In T3 Code, resolve models with `orchestrator_capabilities` and start each candidate with `delegate_task` and `isolation: "worktree"`. Elsewhere, use the harness's subagent tools and one git worktree per candidate. If a model is unavailable, drop that seat, keep at least two runners, and say so. Do not substitute.

## Fan out

Start all candidates in parallel. Each gets the task, any shared grounding, and an instruction to produce the artifact plus a short rationale: the alternatives it considered and what it rejected.

If a candidate produces nothing, continue with the rest and note the dropout.

## Judge

When all candidates finish, start one read-only judge on a strong model from a different provider than yours. Give it the rubric and the candidates, labelled by path, not by model. It scores each candidate on each criterion and recommends a base. If no other provider is reachable, skip the judge and say so.

## Pick

Read every candidate end to end before picking. Score each against the rubric criterion by criterion, then compare with the judge. Agreement confirms the pick. Disagreement means one of you is biased or the rubric was ambiguous, so read both rationales before deciding.

Pick the base a future maintainer can extend most easily. When two feel tied, prefer the smaller API or the cleaner boundary.

## Graft

Walk each losing candidate once more for what is worth porting into the base. That is usually one or two things per candidate. Fold each graft in by hand so the result still reads as one design. Do not paste mechanically.

If the candidates converge on one shape, that is strong agreement: note it and ship that shape. If they diverge wildly, the frame was under-specified. Reframe and run again, do not average them.

## Verify

Verify the result like any other change, by running it. If verification finds a problem the arena missed, either the frame was wrong (reframe and rerun) or a candidate caught it and the graft missed it (go back to Graft). Do not paper over it.

## When the artifact is a UI to choose by eye

The user is the judge. Each candidate builds one variant under the `prototype` skill's UI conventions, and gets a different direction in its brief so the variants differ in structure, not colour. Bring every variant onto one route behind the prototype switcher in the main checkout, then show the user that route as the prototype skill describes. Skip Judge and Pick. Graft after the user chooses.

## Reply

The result and a short synthesis note: the base and why, the judge's verdict or that it was skipped, each graft with its source candidate, what was rejected and why, any convergence or dropouts, and the verification result. Remove the candidate worktrees once the result is verified.
