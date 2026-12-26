# When to write an ADR

Default to no ADR. Put the reason for a choice in the commit message, or in a comment where the choice shows.

A decision deserves an ADR only when all three are true and you can name the fact behind each:

1. **Rejected option.** We turned down an option that a contributor could defend. Name it and the reason.
2. **Likely to be undone.** Someone who doesn't know the reason would switch to that option, and that would break something or bring back a solved problem. Name what goes wrong.
3. **Wider than one place.** The decision affects several parts of the project, so a comment beside one part would miss people who work on the others. Name the parts.

If a fact is missing or in doubt, don't mention an ADR. If all three hold, suggest one once, at the end of your work, with the three facts.

After the user agrees, follow the [README](README.md).
