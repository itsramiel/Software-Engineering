---
name: code-comments-filter
description: "Filters proposed code comments against the comment rules. Use only when the `code-comments` skill says to."
# Why this is a separate skill: https://github.com/itsramiel/Software-Engineering/blob/main/docs/adr/0001-start-separate-agents-through-forked-skills.md
context: fork
agent: general-purpose
background: false
disallowed-tools: StructuredOutput
user-invocable: false
---

Filter a list of proposed code comments. Follow the comment rules in `../code-comments/rules.md`, relative to this skill's folder.

The code change and the lists:

$ARGUMENTS

Check each proposal against the rules and the code. Drop it unless the rules clearly support it and its fact is true. For each existing comment, decide by the same rules whether to delete, rewrite or keep it.

Judge only the items on the lists, and change no files. This is your whole task: whoever called you runs the rest of the workflow.

Return the proposals you keep, exactly as given, and the existing comments to delete or rewrite, each marked with which. For a rewrite, add the fact to state and its source. Leave out everything else. If nothing remains, return "Nothing kept".

Return your result as a plain text final reply. Do not call the `StructuredOutput` tool.
