---
name: code-comments-writer
description: "Writes the code comments that the filter kept. Use only when the `code-comments` skill says to."
# Why this is a separate skill: https://github.com/itsramiel/Software-Engineering/blob/main/docs/adr/0001-start-separate-agents-through-forked-skills.md
context: fork
agent: general-purpose
background: false
disallowed-tools: StructuredOutput
user-invocable: false
---

Write code comments for the items below. Load the `writing-documentation` skill, and follow the comment rules in `../code-comments/rules.md`, relative to this skill's folder.

The code change and the items:

$ARGUMENTS

Write a comment for each proposal, at its place. Delete or rewrite each existing comment as marked. Make no other edits: the code and all other comments stay as they are. This is your whole task: whoever called you runs the rest of the workflow.

Return each item's place and what you did there.

Return your result as a plain text final reply. Do not call the `StructuredOutput` tool.
