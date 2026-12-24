# Side effects

Find what the change breaks outside itself. Look at:

- every caller and user of what the change alters or removes;
- data already stored, and messages, files or settings in the old shape;
- behavior that others rely on and that the change alters without need;
- state, resources and settings shared with other code;
- dependencies the change adds, removes or updates.

**Proof:** the code or data outside the change that is affected, a specific input or state that can occur, and the wrong result.

Done when you have traced everything the change alters or removes to each place that relies on it.
