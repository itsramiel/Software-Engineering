---
name: plan-tests
description: "Turns a plan into drafted tests: behaviors, then cases, then code, with the user's approval at each step."
disable-model-invocation: true
arguments: [plan, file]
argument-hint: "[plan] [file to resume]"
---

Turn the plan at `$plan` into drafted tests, from the top down: behaviors, then each behavior's cases, then each case's test. The user approves every step before the next one starts.

If no plan was given, reply "No plan given: pass a path, URL or the plan text." and stop.

## Setup

1. Load the `writing-tests` skill. Its rules apply to every behavior, case and test below.
2. If `$file` was given, read it and resume: behaviors without cases resume at step 2, and cases without code resume at step 3. Otherwise create a file in the system temp directory and give the user its path.

## The file

Write each item into the file as soon as the user approves it, in this outline:

```
## <behavior>
### <case>
<test code>
```

## Steps

Finish each step for every behavior before starting the next step.

1. **Behaviors.** List what the plan adds, changes or removes, as seen by whoever the change serves: the end user of an app, the caller of a library, the agent or person running a skill. Write each behavior as one sentence about what that user sees happen. Include the behaviors the plan implies as well as those it states. Mark a behavior as changed or removed where that helps the reader. If the plan yields no behaviors, say so and stop. The user approves the whole list.

2. **Cases.** For each behavior in turn, list the cases that test it, each with the layer it runs at. Draw cases from the ways the behavior can fail, whether or not the plan names them. Give each case its own reason to fail, so no two cases catch the same bug. The user approves each behavior's cases before the next behavior.

3. **Sketches.** For each case, read the code under test and its existing tests, then sketch the test's Arrange, Act and Assert in a few lines of prose. The user approves each case's sketch.

4. **Code.** For each case, draft the test from its approved sketch in the project's language and test framework. The user approves each case's code.

The work is done when every case in the file holds approved code.
