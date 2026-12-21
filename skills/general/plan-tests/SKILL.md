---
name: plan-tests
description: "Turns a plan into drafted tests: behaviors, then cases, then code, with the user's approval at each step."
disable-model-invocation: true
arguments: [plan, file]
argument-hint: "[plan] [file to resume]"
---

Turn the plan at `$plan` into drafted tests, from the top down: behaviors, then each behavior's cases, then each case's test. The user approves every step before the next one starts.

Each sketch and each piece of code covers the test alone. Whoever moves the tests into the repo picks their files, imports and suites, so sketches and code leave those out.

If no plan was given, reply "No plan given: pass a path, URL or the plan text." and stop.

## Setup

1. Load the `writing-tests` skill. Its rules apply to every behavior, case and test below.
2. Study the system where the plan touches it: its architecture, modules, data flow and the boundaries between them; what its existing tests cover; and how the project tests, from framework and layers to helpers and conventions. This step is done when you have read every part of the system the plan touches, along with its callers and its tests.
3. If `$file` was given, read it and resume: behaviors with neither cases nor a nothing-to-draft line resume at step 2, and behaviors whose cases to draft hold no code resume at step 3. Otherwise create a file in the system temp directory and give the user its path.

## The file

Write the behaviors into the file once the user approves the full list in step 1, and every later item as soon as the user approves it. The file keeps the groups the user reviewed, in this outline, and holds nothing else.

```
## <a>. <area>
**<kind>**
### <b>. <behavior>
**<group>**
**<layer>**
#### <case>
<test code>
```

The `<layer>` line appears only under To draft. Items under Update and Delete hold no code. A behavior with nothing to draft holds its nothing-to-draft line in place of groups.

## Steps

Finish steps 1 and 2 for every behavior before starting step 3. Then take one behavior at a time through steps 3 and 4, finishing its code before sketching the next behavior's cases. Behaviors with no cases to draft skip steps 3 and 4.

1. **Behaviors.** List what the plan adds, changes or removes, as seen by whoever the change serves: the end user of an app, the caller of a library, the agent or person running a skill. Write each behavior as one sentence about what that user sees happen. Include the behaviors the plan implies as well as those it states. If the plan yields no behaviors, say so and stop.

   Group the behaviors by area, and split each area into New, Changed and Removed, leaving out the kinds an area lacks. Order the areas so that each comes before any area whose behaviors depend on it. Number the areas, and number the behaviors from 1 within each area. When text names a behavior away from its area's heading, write it as `<a>.<b>`, such as `3.1`. Give each changed or removed behavior a `Today:` line that says what happens before the plan.

   ```
   **<a>. <area>**

   New
   <b>. <behavior>

   Changed
   <b>. <behavior>
      - Today: <what happens before the plan>
   ```

   Find every behavior before showing any. Then take the user through the list in three stages:

   1. **Outline.** Show each area's number, name and behavior count, and why the areas come in this order. The user approves the areas.
   2. **Areas.** Show one area per message, in the format above. The user approves each area before the next. When an answer changes an approved area, edit and renumber that area, and show its changed behaviors in the next message for approval.
   3. **Full list.** Show every area in the format above. Once the user approves it, write it into the file.

2. **Cases.** For each behavior in turn, list the cases that test it. Write each case as one line: given a state, when an action happens, then an outcome. Draw cases from the ways the behavior can fail, whether or not the plan names them. Give each case its own reason to fail, so no two cases catch the same bug. List only cases that no existing test catches. The user approves each behavior's cases before the next behavior.

   Sort the cases into groups, leaving out the empty ones:

   - **To draft**: new cases, grouped by the layer they run at.
   - **Update**: existing tests that a changed or removed behavior breaks. Write one item per behavior: a one-sentence summary of the change the tests need and the feature or module they test. Whoever makes the change finds the fixtures, helpers and files it touches, so the summary leaves them out.
   - **Delete**: existing tests that test a removed behavior. Write one item per removed behavior, naming the feature or module the tests cover.

   Cases under To draft are the cases to draft. Number the items across the groups.

   When every group is empty, show the nothing-to-draft line instead, naming the feature or module whose tests catch the behavior. The user approves it like a list of cases.

   ```
   ### To draft
   **<layer>**
   <n>. Given <state>, when <action>, then <outcome>.

   ### Update
   <n>. <change> in the tests for <feature or module>.

   ### Delete
   <n>. Delete the tests for <removed behavior>.
   ```

   ```
   Nothing to draft: the tests for <feature or module> catch this behavior.
   ```

3. **Sketches.** For each of the behavior's cases to draft, read the code under test and its existing tests, then sketch the test's Arrange, Act and Assert, naming the real fixtures, calls and checks. Show all the behavior's sketches in one message. The user approves them as one batch. After any change, show the whole batch again.

   ```
   <n>. <case>
      - Arrange: <what the test sets up, and with which fixtures, helpers or stubs>
      - Act: <the call it makes>
      - Assert: <the exact checks>
   ```

4. **Code.** For each of the behavior's approved sketches, write the test in the project's language and test framework. Show all the behavior's tests in one message: a new test's code, and an updated test as a `diff`. The user approves them as one batch. After any change, show the whole batch again. Once the user approves the batch, write its tests into the file.

   If a test calls a helper, fixture or stub that doesn't exist yet, show its code in a second block below the test. Show each helper once, with the first case that uses it. Later cases call it by name.

   ````
   <n>. <case>
      ```<language or diff>
      <test code>
      ```
      ```<language>
      <new helper code>
      ```
   ````

The work is done when every case to draft in the file holds approved code.
