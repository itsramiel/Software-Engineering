# Gaps

A **gap** is a fact the plan misses that breaks what its level has to show: a requirement or limit the plan doesn't meet, a project rule or decision it conflicts with, or something it builds that already exists. Costs, risks and trade-offs the plan doesn't mention are not gaps, and neither is anything the level leaves out.

Places to look, as far as the level reaches:

- Requirements and the limits of the systems involved.
- Project rules and decisions: `AGENTS.md`, `CLAUDE.md`, `README.md`, `CONTEXT.md`, ADRs, and the conventions of nearby code.
- Existing code that already does what the plan builds, and the callers, users and tests of what it changes.
- Edge cases and failure paths.

Done when you have searched each system, module or file the plan touches for facts that break what the level has to show.
