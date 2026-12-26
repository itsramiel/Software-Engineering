---
name: writing-code
description: Provides rules on how to write code in software. Use whenever writing, editing, reviewing, or planning software code.
---

# Code Rules

All code written must adhere to the following rules

## Control Flow

**Keep nesting shallow with guard clauses**:

- Each level of nesting is another condition the reader must hold in mind; prefer flat over deeply nested.
- Handle special cases and exits up front with guard clauses, leaving the nominal path unindented.
- Persistent deep nesting signals logic that should be extracted into its own function.

## Clarity Principles

**Prefer clarity over cleverness**:

- Code is read far more often than written; when several approaches work, choose the one easiest to read, even when it is harder to write.
- Distrust clever constructs: that the language permits a trick is not a reason to use it. Reach for the obvious form first.
- If you can't explain a piece of code simply, treat that as a signal to simplify it rather than to add a comment.

## Functions

**Make each function do one thing**:

- A function does one logical operation its name fully describes, at one level of abstraction. If you can't name it for what it does, its responsibilities are tangled.

## Structure & Modularity

**Build deep modules: hide complexity behind small interfaces**:

**Hide implementation behind clean boundaries**:

- Keep internal state and helper types private; expose abstractions, not internals, including in generated docs.
- Wrap third-party APIs behind an adapter so a vendor change touches one place.

## Dependencies & Coupling

**Depend on abstractions, not implementations**:

- Reference the narrowest interface that meets your need; hide what is likely to change behind a stable boundary.

**Pull complexity downward**:

- Make the implementer absorb the pain, not every caller; prefer a complex implementation over a complex interface used by many.

## Safety

**No non-null assertions**:

- Never use a non-null assertion. Always prove it

## Comments

**Leave comments to `code-comments`**:

- Write the code without comments. Leave existing comments as they are, and move or remove one only together with the code it sits on.
- Once a change to a repo's code is done, and before you commit it or report back, run the `code-comments` skill on that change.
