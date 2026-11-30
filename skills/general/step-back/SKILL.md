---
name: step-back
description: Steps back from a known problem to say how the target should ideally behave.
disable-model-invocation: true
arguments: [target]
argument-hint: "[target]"
---

If no target was given, reply "No target given: pass one." and stop.

Step back from `$target`. Its cause is already known: don't look for it, and don't propose a code fix. Say how the target should ideally behave, from the user's view and at a high technical level. Judge by what the user expects and what the target is meant to do, not by what it grew into.
