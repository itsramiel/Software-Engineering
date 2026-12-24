---
name: implementation-review
description: "Reviews an implementation for departures from its plan, wrong behavior, side effects, poor fit and weak tests, and reports what it finds. Use only when the user, or the plan being implemented, asks for the finished code to be reviewed. Pass the plan if there is one, as a path, URL or text."
context: fork
agent: general-purpose
background: false
argument-hint: "[plan] [PR, branch or commit range]"
---

Review an implementation. You are the lead: checkers find problems, second-look agents keep or drop each one, and you merge and report what they return.

Arguments: $ARGUMENTS

A PR, branch, or commit range in the arguments is the code to review. A path, URL or text that describes the work is the plan. Both are optional.

## Steps

1. **Set the scope.** Without a given target, the code to review is every change on the current branch since it left the main branch, including uncommitted and untracked files. If the plan file is part of the change, leave it out of the scope. If there is nothing to review, reply "Nothing to review." and stop.

   If the target isn't what is checked out, put it in a temporary copy outside the repo and review it there. If the plan came as text, save it to a file in the system temp directory.

2. **First look.** Start one general-purpose sub-agent per check file in this skill's `checks/` folder, all in parallel:
   - `checks/plan.md`, only when there is a plan
   - `checks/correctness.md`
   - `checks/side-effects.md`
   - `checks/fit.md`
   - `checks/tests.md`

   Give each one the first-look brief below, filled in. Only the plan checker learns that a plan exists: its brief also carries the line "The plan is at `<plan>`."

3. **Merge.** Combine findings that describe the same problem, and turn repeated breaks of one rule into one finding that lists every place.

4. **Second look.** Start one general-purpose sub-agent per merged finding, all in parallel, each with the second-look brief below, filled in. Drop every finding its agent drops.

5. **Report.** Load the `writing-documentation` skill, then write the report in the format below. Remove the temporary copies and files the review made.

## First-look brief

> Review the code change `<how to get the change: the folder, the diff command, and the untracked files>` by doing the check described in `<absolute path of the check file>`.
>
> Read the code around the change as far as the check needs. Learn what the change is for from the code itself: leave commit messages and PR descriptions unread.
>
> Report only problems the change causes or exposes, and only those that would hurt someone who uses the code or make the code clearly harder to change. A broken written rule always counts. Written rules are the `writing-code` and `writing-tests` skills and the rules the project has written down. A matter of taste that no rule covers never counts.
>
> You can run tests and small experiments. Leave the repo and its working copy unchanged: anything that needs an edit happens in a temporary copy outside the repo, which you remove when done.
>
> Return each finding as:
>
> - **Problem:** what is wrong, in one sentence.
> - **Where:** file:line.
> - **Proof:** what the check file asks for. A finding needs proof.
>
> State the problem as a fact, with no fix, suggestion, or recommendation.
>
> If the check finds nothing, return "No findings". If you couldn't do part of the check, say which part and why.

## Second-look brief

> Decide whether to keep or drop one finding from a code review, by following `<absolute path of this skill's second-look.md>`.
>
> The code change: `<how to get the change>`
>
> The plan: `<plan, or "none">`
>
> The finding, from the `<check>` check:
>
> `<finding>`

## Report format

One list, ordered by how much harm each problem does, largest first:

```
### <n>. <problem, in one sentence>

**Check:** <Plan, Correctness, Side effects, Fit or Tests>
**Where:** <file:line>
**Proof:** <the proof, as the second look left it>
```

The report holds only the findings that were kept, or "No findings." when there are none. It states problems, and leaves fixes, recommendations, and any overall verdict out. If part of a check couldn't be done, one last line says which part and why.
