# Start separate agents through forked skills

## Context

Some skills give steps to separate agents. For example, `code-comments` has other agents filter and write the comments, so that the agent that wrote the code doesn't judge its own. These skills have to work wherever an agent runs them, including in a Claude Code dynamic workflow. No agent there has the `Agent` tool, not even one started by a forked skill, so none can start a sub-agent. They can all run a skill with `context: fork`, which gets its own agent. We tested this in Claude Code 2.1.358.

## Decision

When a skill that agents can run needs a separate agent, that agent's task is a skill of its own with `context: fork`.

## Rejected option

**Start the agent with the `Agent` tool.** This keeps everything in one skill, but the step can't run in a dynamic workflow.

## Consequences

- Each separate agent adds a skill, which must be installed with the skill that uses it.
- Reconsider this if agents in a dynamic workflow can start sub-agents.
