---
name: plan-verification
description: "Plans how an agent will show that finished work does what it promised, by exercising the real thing."
disable-model-invocation: true
argument-hint: "[target]"
---

Agree with the user on how an agent will verify this target once it is built:

$ARGUMENTS

The verification gives the user the confidence to hand the work over: it shows the result working end to end, the way it will be used. This skill ends with the agreed plan. Building the target and running the verification happen elsewhere.

If no target was given, reply "No target given: pass a path, URL or text." and stop.

## What to verify

A **behavior** is something the target promises that whoever it serves can observe: a person using an app, a caller of an API, another system.

A **scenario** is one continuous run of the real thing: a starting state, the actions or events that follow, and the results that prove one or more behaviors.

- Show each behavior the target adds or changes once, in its ordinary case. Behaviors that happen in one flow share a scenario.
- A failure case is a behavior only when the target promises it. Other failure and edge cases belong to tests.
- Keep only what is specific to this target. Checks that would read the same for any work in the project, such as lint, tests and builds, are a given.
- Start each scenario the way it starts in real use, against a running system. A database or log can confirm a result, but the action or event itself has to happen.
- A **stand-in** is anything that replaces a real part, such as a payment sandbox, seeded data, or a scheduled job started by hand. Name each one, so that the user can accept or reject it.

## Steps

1. **Study.** Read the target and every part of the project it touches, including how the project is run and how its systems are reached.

2. **Scenarios.** Show the behaviors, then the scenarios that prove them, in one message. Every behavior appears in a scenario's `Proves` line or under `Not shown`. Wait for the user's approval.

3. **Access.** Find how to reach each system, account and piece of data the approved scenarios need, and try it with a harmless read-only step. List all of it, each item marked working or missing, so that the user knows what the agent will use. List only what is specific to the project: everyday tools are a given.

   Settle each missing item with the user: they provide it, it becomes something to set up before the run, or the scenario changes to do without it. Show a changed scenario again.

   Wait for the user's approval of the list.

4. **Plan.** Show the full plan in one message, in the format below. An agent that never saw this conversation has to be able to run it from the text alone. The user decides where it goes.

## Format

```
## Scenarios

### <n>. <what happens>

**Proves:** <the behaviors this scenario shows>
**Start:** <the state before the first action or event>

1. <action or event>
2. <action or event whose result proves a behavior>
   - **Expect:** <the result>
   - **Evidence:** <what the agent captures to show it>

**Stand-ins:** <what replaces a real part, and which part>

## Access

- **<system, account or data>:** <how the agent reaches it, and in which environment>
  - **Set up first:** <what must exist before the run>

## Not shown

- <behavior>: <why it can't be shown>
```

`Expect` and `Evidence` go only under an action or event whose result proves a behavior. Leave out `Stand-ins`, `Set up first` and `Not shown` when there is nothing to put in them.

For a secret, `Access` names where it is kept, not its value.
