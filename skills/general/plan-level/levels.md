# Technical Plans

A technical plan has three levels: the Approach Plan, the Design Plan, and the Implementation Plan. Each level adds detail to the one before it and answers a different question.

## Why levels

Detail spent on a wrong design is wasted. A plan full of implementation details takes longer to write, review, and revise. It also overwhelms a reader who sees it for the first time, so they approve it without understanding it or miss details that matter.

A short plan takes less time to review, whether the reviewer is a teammate, the author, or an agent. Each level lets the reviewer judge one question before the next level adds detail.

Not every task needs all three levels. The scope and complexity of the task decide where its plan starts.

## Everything a plan relies on must hold

A plan at any level may leave things out, but everything it states or relies on must be true.

For example, a short plan proposes polling a third-party API every minute. It doesn't need to say how the polling works. But if the API allows 100 calls a day, the plan can't work. At every level, check that everything the plan relies on holds true.

## Approach Plan

**Answers:** Which approach?

**Includes:** The approach, and each option rejected with its reason.

**Leaves out:** Anything a reviewer doesn't need to judge the direction.

**Review checks:** Is this the right direction?

## Design Plan

**Answers:** What is the complete design that meets every requirement and limit?

**Includes:**

- The parts of the design, what each one does, and how they fit together.
- How the design meets each requirement, handles each edge case and failure mode, and stays within the limits of the systems involved.
- Every choice that changes what the system does, what it promises at its boundaries (APIs, data flows, permissions, user-visible behavior), or whether the plan can work.
- A short note on how far the target is from the current code.

**Leaves out:**

- Implementation choices. If two implementations could choose differently and both meet the Design Plan, the choice belongs in the Implementation Plan.
- How to change the current code. A Design Plan describes the target state, and the current code doesn't bound it.

**Review checks:** Does the plan show the complete design? Does that design meet every requirement and limit?

## Implementation Plan

**Answers:** How do we build it?

**Includes:** The implementation choices that achieve the Design Plan.

**Leaves out:** Small local choices, such as names, which stay with whoever implements it.

**Review checks:** Could a person or an agent build it without making any choice that changes behavior or structure?
