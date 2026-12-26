---
name: pr
description: Opens a PR. Use whenever opening or drafting a PR.
---

Open a PR for the work at hand. A request to open a PR is the go-ahead for every step it takes, so go straight through. Once the PR is open, reply with only its link.

## Commits

Make each commit one full unit of work: a change that makes sense on its own. A PR has as many commits as it has units.

Find the units in the work as a whole, committed or not, and leave out changes that aren't part of it. Then commit each unit. If the branch has commits that don't match the units, replace them in one pass that also takes in the uncommitted changes.

## Description

Write the description from this template. Fill a section only from what the change and its checks give you, and drop any section left empty. Add a section of your own when the content needs one.

```markdown
## Summary

<visual>

## Why

<visual>

## Approach

<visual>

## Tests

## Evidence

Closes #<issue>
```

Skip the preamble. Cut any sentence that the title or the diff already tells the reviewer. Write the prose with the writing-documentation and writing-from-conversation skills.

Open Summary with a visual of the change at a glance. Open Why and Approach each with a visual unless the prose alone makes the point as clearly. Give each visual its own point, and draw it with the visualizing skill as the smallest view that makes that point clear.

### Sections

**Summary**: what the change does, in a few plain sentences. When the reason fits in the same sentence, give it here and drop Why.

**Why**: the problem or motivation behind the change.

**Approach**: how the change works, in a few sentences: the mechanism and how its parts connect. Describe what the parts do; the diff already shows which files and functions hold them.

**Tests**: the behaviors the tests check, one bullet per behavior, each written as what the change's user sees happen. Several tests can cover one behavior. The user is whoever the change serves: the end user of an app, the caller of a library, the agent or person running a skill.

**Evidence**: how you checked that the change works, such as screenshots, video or CLI output. Show only what the reviewer has no other way to see; a passing CI check, for example, already shows on the PR. When the change alters what the user sees happen, show a short before and after. For a behavior with no earlier form, the after is enough. Choose between screenshot and video with the ui-evidence skill, and upload them with the gh-attachments skill.

**Closes**: end with `Closes #<issue>` when the PR resolves an issue.
