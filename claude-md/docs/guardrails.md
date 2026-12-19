# Guardrails for `source.md`

This doc keeps `source.md` tight as bullets get added, edited, removed, and reorganized over time.

## What drift looks like

Six patterns this doc is built to catch:

- **Rule inflation** — every misbehavior becomes a new bullet; principles drown in one-off corrections.
- **Specificity creep** — bullets become recipes (specific tools, flags, exact phrasings) instead of behaviors.
- **Hedging** — qualifiers ("usually", "when appropriate") defang the rule.
- **Paragraph density** — bullets become multi-idea paragraphs that aren't scannable, where they should have been split.
- **Restating** — bullets paraphrase nearby bullets or the section header.
- **Stale rules** — bullets stay forever even after the underlying problem is gone.

The rules below catch these at the moment a change is being made, before it lands in `source.md`.

## Rules

Every change to `source.md` must conform to these rules. Each rule names its trigger; skip any whose trigger doesn't apply.

### Bullets state behaviors, not procedures

A bullet names *what* to do, not *how* to do it. Specific tools, flags, or exact phrasings belong in a Preferences section at the end of `source.md`. Add the section when the first one arrives.

*Triggers when: a change adds or modifies a bullet.*

### Bullets are evergreen, not incident-driven

A bullet must stay useful when the specific tool, phrase, or scenario that prompted it disappears.

*Triggers when: a change adds or modifies a bullet.*

**Worked example.** After a session where Claude ran `npm install` without permission and broke a lockfile:

- ❌ *Incident-driven:* "Don't run `npm install` without asking — it can break the lockfile."
  Names a tool, names a consequence. Stale the day you switch package managers.
- ✅ *Evergreen:* "Before any change outside the conversation, the user's last message must contain an imperative for this specific action."
  Same insight, tool-agnostic, doesn't expire.

The test: *if the specific tool/phrase that prompted this bullet disappeared tomorrow, would the bullet still be useful?*

### Bullets don't hedge

No "usually", "when appropriate", "consider". The doc's posture is confidence.

*Triggers when: a change adds or modifies a bullet.*

### Bullets are scannable, one idea each

Each bullet reads at a glance and carries one idea. If you join ideas with "and" / "also" / "additionally", split. If a bullet runs more than 2 lines, tighten the prose — or if the length is from bundled ideas, split.

*Triggers when: a change adds or modifies a bullet.*

### Bullets live in the section a triggered reader would search

The section name should match the situation that fires the bullet. If a frustrated reader hits the trigger, would they look here?

*Triggers when: a bullet's section changes, or a section is renamed, created, or merged.*

### Removed bullets earn their place before deletion

Absence of a recurring problem is not evidence the rule is unneeded — it may be evidence the rule is working. Before removing, recall why the bullet was added and whether the underlying risk is actually gone.

*Triggers when: a bullet is deleted, including via fold or merge.*

### Each bullet carries meaning the rest doesn't already carry

Restating, scaffolding, recapping — out.

*Triggers when: a change adds or modifies a bullet.*
