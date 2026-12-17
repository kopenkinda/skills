---
name: council
description: Trigger this if the user says 'council'.
---

# Council

Before an audit, address outstanding PR comments, fix known issues, and run
relevant checks. Give council the updated implementation; do not defer known
fixes until reviews return. If the user wants to discard the implementation
and explore new ideas, skip fixes to code being replaced.

Bring in three delegates to help with the user's request, usually for review
or feedback. Use one strong model from each of three different providers, at
high reasoning effort. If the user's instructions name council members, use
those. Otherwise pick the latest flagship model from each provider, for
example Claude Opus, GPT Sol, and Gemini Pro.

In T3 Code, use `orchestrator_capabilities` to resolve the models, then
`delegate_task` to start one delegate per model in parallel. Elsewhere, use
the harness's subagent tools. If you cannot reach three providers, or a named
member is unavailable, report it instead of substituting.

Give each delegate the request and relevant context. For review or feedback,
keep their work read-only. Collect their responses and summarize the useful
findings, disagreements, and recommended next steps.

For a code review, ask each delegate for a score out of 10.
Count each full review pass as one round.
A fresh review after fixes starts a new round.

If the work ends in a pull request, put the results in the PR description.
Put this section before the model and harness line at the end:

```markdown
## Council review

Rounds: 2

| Delegate | Round 1 | Round 2 |
| --- | --- | --- |
| Claude Opus | 7/10 | 9/10 |
| GPT Sol | 8/10 | 10/10 |
| Gemini Pro | 7/10 | 9/10 |
```

If a delegate gives no score, write `no score`. Do not invent one.
If the PR is open, edit the description. Do not post a comment for this.
If there is no PR, put the same results in the final reply only.

## Adversarial mode

Use this mode only when the user asks council to interrogate, break, or stress
test the work. The delegates stop reviewing and try to break the change. A
finding survives only when a run proves it.

State the intent of the change in a sentence or two, from the user's request,
the commits, and the PR description. Ask the user if it is unclear.

Each delegate needs its own checkout, because it writes and runs repros. In
T3 Code, pass `isolation: "worktree"`. A worktree starts from the last commit,
so if the scope includes uncommitted edits, save them as a patch outside the
repo and have each delegate apply it first. Give each delegate the scope, the
intent, and this brief:

> Break this change. Prove each finding with a run against the real code: a
> failing test, a repro script, or command output that shows the wrong
> behavior. For a design or plan, run a prototype or probe the current tree.
> Keep repros in your own checkout. Never touch production data or shared
> services. Report each finding with a title, the exact command, the output it
> printed, and the output the intent requires. Leave out anything you did not
> run: style, naming, structure, and risks that need a future change to
> matter. No findings is a valid result. End with a score out of 10.

Rerun each finding's command yourself. Keep a finding when the output shows
the failure and the failure breaks the intent. Drop the rest. Merge findings
that share a root cause.

Report the intent, then each verified finding with its command, its output,
how it breaks the intent, and which delegates found it. Say "no verified
findings" when none survive. For each delegate, give the count of dropped
findings and why.

## After the reviews

If you agree with their recommendations, make the changes and request a fresh
review after. Continue this process until all delegates are satisfied with the
outcome.

Do not let repeated reviews result in scope creep. It is your job to fight to
keep scope limited.
