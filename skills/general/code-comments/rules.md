# Comment Rules

**Describe only what the comment sits on**:

- A comment may describe only the code it sits on — what it is, does, or means. Never what's done with it, what happens to it later, or how another unit works; that belongs where that code lives.
- Never comment on code that isn't there.
- A value (data, event, enum, constant, parameter) has no behavior — state what each part means, not its journey through the system.

**Unobvious Why**:

- Why — the reason behind a choice the code can't show.

**API Boundary**:

- Describe how to use it, not how it works. A consumer should be able to use it correctly from the comment alone, without reading the implementation or depending on details the contract doesn't promise.

**Prose Clarity**:

- Use complete, dense, well-punctuated sentences a reader understands without decoding.

**Don't comment the obvious**:

- Cut comments that echo the syntax, name, or signature.
- Skip line-by-line narration and trailing notes that a competent engineer could understand by reading the code or docs

**Don't comment the making-of**:

- Leave out the circumstances that produced the code, such as the question that prompted it or what the author had to learn along the way, because the reader sees only the code as it stands.
- Don't describe what the code used to be or how it changed. If an old approach is a trap a reader could bring back, put the warning on the code that would change, and phrase it as a rule about that code.
- Don't reference the work that produced the code: plans, specs, task lists, steps, phases. A link to a source that explains why the code is this way, such as a bug report, an upstream issue, or a discussion, is welcome.
- Judge what needs saying against the code's audience — a competent engineer in this stack — not against whoever raised the point that led to the change.
- Test: would the comment make sense to, and help, a reader who knows nothing of how the code came to be? If no, cut it.

Recommended: `// Don't batch these writes. The driver deadlocks on concurrent flushes.`
Not recommended: `// Changed from batched writes to sequential to fix a deadlock.`

Recommended: `// Works around Safari firing resize before layout settles. See #482.`
Not recommended: `// Implements step 3 of the auth migration plan (#310).`

**Don't excuse bad code with comments**:

- A comment can't redeem confusing code — rename, extract, or restructure instead.
- Reach for a comment only once the structure itself can't be made clearer.
