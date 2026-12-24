# Correctness

Find where the changed code does the wrong thing: it crashes, loses or corrupts data, returns a wrong result, or goes against what its own names, types, docs, tests or callers say it does.

Follow each changed path through:

- its ordinary case;
- the edge cases its inputs and state can reach;
- each way a call it makes can fail, including errors that are swallowed or hidden behind a default value;
- work that overlaps, repeats, arrives out of order or stops halfway, where that can happen.

Include security when the change handles untrusted input, permissions or secrets, and speed when it runs often or over a lot of data.

**Proof:** a specific input or state that can occur, the path it takes through the code, and the wrong result.

Done when you have followed every changed path through each of these.
