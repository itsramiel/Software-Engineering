---
name: to-plan
description: "Turns the shared understanding in a conversation into a written plan, or edits an existing plan."
disable-model-invocation: true
argument-hint: "[where the plan goes, or the plan to edit and what to change]"
---

Write the shared understanding from this conversation as a plan. If the user names an existing plan, edit that plan to match the shared understanding.

Arguments: $ARGUMENTS

A plan has two readers who never saw the conversation: a teammate who skims it and signs off, and an agent who builds from it.

The plan holds what was settled and nothing more. Leave out anything undecided, and say nothing about it in the plan or in your reply.

Load the `writing-documentation` and `writing-from-conversation` skills for the text, and the `visualizing` skill for the visuals. Every rule below applies to an edit as it does to a new plan.

Put the plan where the user says. If they haven't said, write it to a file in the system temp directory and give them the path.

## Structure

```markdown
# <title>

## Why

## Approach

## <a part of the subject>

## <another part of the subject>
```

**Why**: the problem, opportunity or request behind the plan.

**Approach**: an overview of what the plan does about it, short enough to read together with Why on one screen.

**Subject sections**: the details of the approach. Name each heading after the part of the subject it covers, and choose as many sections as the subject needs.

Add Risks, Testing, Verification or Out of scope only when the shared understanding covers it.

## Building up a point

When a point has parts that depend on each other, build it up. Start from what the reader knows and give the simplest version of the idea. Then add one part at a time, each solving a problem the previous version left. State a simple point directly.

Built up:

> An edit made offline is lost, because the app sends it once and drops it on failure.
>
> The app saves each edit on the phone first, in a list called the outbox. Once online, it sends the list in order.
>
> The note may have changed on another device by then. So each edit carries the version it started from, and the server refuses an edit based on an old version.
>
> The app then merges the two versions field by field and sends the result.

All at once:

> Edits go to an outbox with base versions, and a sync worker replays them and merges conflicts per field.

## Visuals

Give Why and Approach each a visual unless the prose alone makes the point as clearly. Give another section a visual only when its point is about structure, order, flow, or before and after.

Place each visual at the step it supports, so that it shows only what the text has built up so far.

## Collapsibles

The **visible text** is what a reader sees with every collapsible closed. It tells them everything they are approving.

A collapsible, written with `<details>` and `<summary>`, holds one of two things:

- **Supporting detail**, titled by its content. This includes small decisions that only fill in a visible one.
- **An answer to a question**, titled as that question. A competent engineer who knows the field would ask it before approving, and neither the visible text nor common knowledge in the field answers it. The answer explains a decision that isn't obvious, or a niche finding from research.

A rejected option appears only as a "Why not X?" question, and only when a reader would immediately think of X and ask why the plan doesn't use it.

Put each collapsible directly under the point it belongs to, and keep it free of other collapsibles. When the answer is one sentence, write it in the paragraph instead.

For example, the plan above says that the app merges two versions of a note field by field. This collapsible belongs under that point, because most engineers would think of the simpler option first:

```markdown
<details>
<summary>Why not let the last edit win?</summary>

Two people often change different fields of the same note, such as its title and its body. If the last edit won, one of those changes would be lost, and neither person would know.

</details>
```

This one is noise, because nobody would propose the option:

```markdown
<details>
<summary>Why not keep the outbox in memory?</summary>

The phone can close the app at any time. An outbox in memory would then lose every edit it holds, so the app saves the outbox to storage.

</details>
```

## Check

The plan is done when both hold:

1. **Nothing is missing.** Go through the settled decisions in the conversation one by one, and find each in the plan, visible or collapsed.
2. **Everything is in its place.** Go through the collapsibles one by one, and move anything the reader is approving into the visible text. Then go through the visible text, and collapse any detail that only fills in a decision.
