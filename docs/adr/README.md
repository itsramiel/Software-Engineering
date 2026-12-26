# Architecture Decision Records

- [What an ADR is](#what-an-adr-is)
- [When to write one](#when-to-write-one)
- [How to write one](#how-to-write-one)
  - [File name and title](#file-name-and-title)
  - [Sections](#sections)
  - [Links from the affected files](#links-from-the-affected-files)
- [How to change one](#how-to-change-one)

## What an ADR is

An architecture decision record (ADR) is a document of at most one page that records one decision and the reason for it. A contributor who questions the decision can read the reason before changing anything.

Other kinds of information belong elsewhere:

- **Commit message:** what one change does and why.
- **Code comment:** a fact about the code beside it.
- **Other docs:** how the project works and how to use it.

## When to write one

Few decisions need an ADR. [When to write an ADR](when-to-write.md) gives the three conditions a decision must meet.

## How to write one

### File name and title

Name the file `NNNN-<decision>.md`, with the next free number in this folder, such as `0002-`. The title states the decision itself, not its topic: "Start separate agents through forked skills", not "Separate agents".

### Sections

Use these four sections, in this order. Leave out anything a reader doesn't need to understand or reconsider the decision. Git has the date, and every ADR on `main` is accepted, so an ADR states neither.

- **Context:** one paragraph with only the facts that forced the choice.
- **Decision:** one or two sentences.
- **Rejected option:** the option a contributor would most likely switch to, and why we turned it down, in one or two sentences. Add another option only if a contributor could defend it, would likely switch to it, and would cause a problem by doing so.
- **Consequences:** at most two bullets: the main cost we accept, and what would make us reconsider.

### Links from the affected files

Link to the ADR from the files it affects, in a comment on the line someone would change to undo the decision. That person opens those files first, and may never look in this folder.

## How to change one

When a decision changes, write a new ADR. Keep the old one, and add a line under its title that links to the new one: `Superseded by [<title>](<file>)`.

Edit an ADR in place only for small fixes, such as a renamed file or a broken link.
