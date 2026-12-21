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
2. Study the system where the plan touches it: its architecture, modules, data flow and the boundaries between them; what its existing tests cover; and how the project tests, from framework and layers to helpers and conventions. This step is done when you have read every part of the system the plan touches, along with its callers and its tests.
3. If `$file` was given, read it and resume: behaviors without cases resume at step 2, and cases to draft that hold no code resume at step 3. Otherwise create a file in the system temp directory and give the user its path.

## The file

Write each item into the file as soon as the user approves it, in this outline. The file holds nothing else.

```
## <behavior>
### <case>
<test code>
```

A case marked `Covered by <test>` or `Delete <test>` holds no code.

## Steps

Finish each step for every behavior before starting the next step.

1. **Behaviors.** List what the plan adds, changes or removes, as seen by whoever the change serves: the end user of an app, the caller of a library, the agent or person running a skill. Write each behavior as one sentence about what that user sees happen. Include the behaviors the plan implies as well as those it states. Mark a behavior as changed or removed where that helps the reader. If the plan yields no behaviors, say so and stop. The user approves the whole list.

2. **Cases.** For each behavior in turn, list the cases that test it, each with the layer it runs at. Draw cases from the ways the behavior can fail, whether or not the plan names them. Give each case its own reason to fail, so no two cases catch the same bug. Mark a case that an existing test already catches as `Covered by <test>`. Where the plan changes or removes a behavior, add each existing test it breaks as a case marked `Update <test>` or `Delete <test>`. Every case without a `Covered` or `Delete` mark is a case to draft. The user approves each behavior's cases before the next behavior.

3. **Sketches.** For each case to draft, read the code under test and its existing tests, then sketch the test's Arrange, Act and Assert in a few lines of prose. The user approves each case's sketch.

4. **Code.** For each case to draft, write the test from its approved sketch in the project's language and test framework. The user approves each case's code.

The work is done when every case to draft in the file holds approved code.
