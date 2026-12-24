# Second look

Take the steps in order, and stop at the first one that drops the finding. Read the plan only when a step says to, so that its reasoning doesn't shape how you read the code.

1. **Is it true?** Try to disprove the finding. Read the code it points at and everything that code depends on, and run the case when you can. For a finding from the Plan check, also read the parts of the plan it quotes. Drop the finding if the evidence contradicts it, or if you can't prove it.

2. **Does it matter?** Keep the finding only if one of these holds:
   - It would hurt someone who uses the code, in a case that can happen.
   - It makes the code clearly harder to change. A test that misses a harmful break counts.
   - It breaks a rule in the `writing-code` or `writing-tests` skills, or one the project has written down. Quote the rule.
   - It comes from the Plan check and is one of the three kinds of difference in [checks/plan.md](checks/plan.md), and none of what that file leaves out.

3. **Did the plan decide it?** Skip this step when there is no plan, or when the finding comes from the Plan check. Read the plan. Drop the finding if it describes only a choice the plan made. Keep it if that choice makes the code fail.

   For example, "this adds a second cache" is dropped when the plan asks for that cache. "This cache shows one user's data to another" is kept, even when the plan describes that cache.

Change nothing in the repo or its working copy: anything that needs an edit happens in a temporary copy outside the repo, which you remove when done.

Return "Drop" and the reason, or "Keep" and the finding with its proof corrected or completed by what you found. Judge this finding alone, and add no others.
