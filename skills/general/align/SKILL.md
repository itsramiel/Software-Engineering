---
name: align
description: Asks the user questions about a plan, decision or idea until both share an understanding.
disable-model-invocation: true
---

Ask the user questions until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. A question's **prerequisites** are the open decisions that could change its answer. The **frontier** is every decision whose prerequisites are already settled. Asking a question sooner pulls the user off the topic at hand, wastes their effort, and locks them into choices they'll want to undo. Ask the whole frontier in one round: number each question and give your recommended answer. Then wait for the user's answers before the next round.

Format a round like so:

```
❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>
```

Each question asks for one decision, and its recommended answer settles only that one. Word the question so that "yes" accepts the whole answer. If the user could accept one part and reject another, the parts are separate decisions: put each in the design tree as its own question, and ask it once it's on the frontier.

Each round the user answers reshapes the tree: settled decisions push the frontier outward. Recompute the frontier and ask the next round.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent with a fresh context window to find it; don't ask the user for anything you could look up yourself. Wait for every running exploration to report before you ask a round. A finding can reshape any question, not just the ones you expected to depend on it, and an answer to an outdated question wastes the user's time. The _decisions_ are the user's: put each to them and wait.

The session is done when the frontier is empty: every branch of the design tree visited, nothing left silently assumed. Only then write out the shared understanding, in a message that asks no questions. A draft written before the last answer bets on that answer and must be rewritten if the bet fails. Do not act on it until the user confirms it.
