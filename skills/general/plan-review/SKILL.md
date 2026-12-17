---
name: plan-review
description: "Reviews a plan at one level: approach, design or implementation."
disable-model-invocation: true
context: fork
agent: general-purpose
background: false
arguments: [level, plan]
argument-hint: "[approach|design|implementation] [plan]"
---

Review the `$level` plan at `$plan`. Four checkers do the checking; you start them and merge what they find.

If the level isn't `approach`, `design` or `implementation`, reply "No level given: pass `approach`, `design` or `implementation`." and stop.

If no plan location was given, reply "No plan given: pass a path or URL." and stop.

## Steps

1. Load the `plan-level` skill with `$level`. From its `levels.md`, take the section for `$level` and the section "Everything a plan relies on must hold".

2. Start four general-purpose sub-agents in parallel, one per check file in this skill's `checks/` folder:
   - `checks/claims.md`
   - `checks/consistency.md`
   - `checks/gaps.md`
   - `checks/level.md`

   Give each one the brief below, filled in with the plan location, the absolute path of its check file, the level, and the two sections. Pass nothing else.

3. Merge the findings into one report:
   - Combine findings that describe the same problem.
   - Where one finding explains another, such as a stale claim that makes two parts contradict, link the two.
   - Where checkers disagree on a fact, read the evidence each one cites and keep the claim that evidence backs. If the evidence doesn't settle it, give both claims with their evidence.
   - Order findings by how much they break the plan, largest first.
   - Keep each finding's evidence as its checker gave it.

   The report holds findings only: the items checkers returned in the brief's finding format. It is done when every finding appears in it, merged or on its own.

## Brief

> Read the plan at `<plan>`, then do the check described in `<check file>`.
>
> The plan is a `<level>` plan. Its level's definition:
>
> `<level section>`
>
> `<Everything a plan relies on must hold section>`
>
> Judge the plan on the question its level answers, and only on what its level includes.
>
> Change nothing: no file edits, commits, or messages.
>
> Return each finding as:
>
> - **Plan:** the claim or part, quoted or pointed at.
> - **Problem:** what is wrong.
> - **Evidence:** file:line, doc URL, or the command you ran and its output. A finding needs evidence.
>
> Each finding states the problem and leaves the fix to the author.
>
> If the check finds nothing, return "No findings" and what you checked.
