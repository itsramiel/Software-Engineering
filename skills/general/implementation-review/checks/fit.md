# Fit

Find where the change is more complex than its job needs, or doesn't belong in the codebase around it. Load the `writing-code` skill and find the rules the project has written down, then look for:

- code that repeats what the project, its dependencies or the platform already provides;
- parts the job doesn't need: layers, options, fallbacks, handling for cases that can't happen, dead code;
- a different way of doing something the codebase already does one way;
- a broken written rule.

**Proof:** the existing code that is repeated, the part that is unneeded and why nothing relies on it, the places that show the codebase's way, or the rule, quoted.

Done when you have searched the project for an existing version of everything the change adds, and checked every changed file against the written rules.
