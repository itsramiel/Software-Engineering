---
name: code-comments
description: "Documents a code change with comments that separate agents filter and write. Use whenever you finish writing or editing code in a repo, including tests, before you commit it or report back."
---

Document the code change you made. You only propose what to document: one separate agent filters your proposals, and another writes the comments.

The change is the code you wrote or edited yourself. Sub-agents that wrote code document their own.

## Steps

1. **Clean up.** Undo your comment edits: remove each comment you added, and restore each one you reworded or deleted while its code stayed. Leave comments that tools read, such as lint suppressions.

2. **Propose.** Read the [comment rules](rules.md). Then go through every file you changed and list:
   - What the rules say to document. Check the comments that went with their code for such facts.
   - The existing comments your change made wrong or pointless.

   Give only what the format below asks for, with no draft comments or arguments. If there is nothing to list, the work is done.

3. **Filter.** Run the `code-comments-filter` skill. Pass it how to get your change (the folder, the diff command and the files) and your lists, and nothing else. Its result is final. If it keeps nothing, the work is done.

4. **Write.** Run the `code-comments-writer` skill. Pass it how to get your change, and the filter's result exactly as returned. The work is done when the writer has handled every item.

Your own report leaves out what the filter dropped.

## List format

```
Proposals
<n>. <file:line>, `<symbol>`
   - Fact: <what the reader needs to know>
   - Source: <where to check it: file:line, a link, or what you ran and what happened>

Existing comments
<n>. <file:line>, `<symbol>`: "<the comment>"
   - Problem: <what your change made wrong or pointless>
```
