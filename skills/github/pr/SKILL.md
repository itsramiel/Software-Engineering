---
name: pr
description: Structures a PR description as short sections a reviewer reads before the diff. Use when writing or editing a PR description, including a draft proposed inside a reply.
---

Write the PR description from this template. Fill a section only from what the change and its checks give you, and drop any section left empty. Add a section of your own when the content needs one.

```markdown
## Summary

## Why

## Approach

## Tests

## Evidence

Closes #<issue>
```

Skip the preamble. Cut any sentence that the title or the diff already tells the reviewer. Write the prose with the writing-documentation and writing-from-conversation skills.

When a visual makes a point in Summary, Why or Approach clearer, draw it with the visualizing skill.

## Sections

**Summary**: what the change does, in a few plain sentences. When the reason fits in the same sentence, give it here and drop Why.

**Why**: the problem or motivation behind the change.

**Approach**: how the change works, in a few sentences: the mechanism and how its parts connect. Describe what the parts do; the diff already shows which files and functions hold them.

**Tests**: the behaviors the tests check, one bullet per behavior, each written as what the change's user sees happen. Several tests can cover one behavior. The user is whoever the change serves: the end user of an app, the caller of a library, the agent or person running a skill.

**Evidence**: how you checked that the change works, such as screenshots, video or CLI output. Show only what the reviewer has no other way to see; a passing CI check, for example, already shows on the PR. When the change alters existing behavior, show a short before and after. For a new behavior, the after is enough. Choose between screenshot and video with the ui-evidence skill, and upload them with the gh-attachments skill.

**Closes**: end with `Closes #<issue>` when the PR resolves an issue.
