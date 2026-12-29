# Global CLAUDE.md

The version-controlled source for `~/.claude/CLAUDE.md` — principle-based guidelines for how Claude should collaborate across all projects.

## Terms

Used consistently across `source.md`, `docs/guardrails.md`, and this README:

- **Principle** — an H2 section in `source.md` (e.g., "Wait for Go-Ahead"). Names one behavior to follow.
- **Bullet** — an item under a principle. Operationalizes the principle into specific guidance.
- **Theme** — informal grouping of principles (Interpretation, Action discipline, Verification, Collaboration, Writing). README-only — themes don't appear as headers in `source.md`.
- **Rule** — an item in `docs/guardrails.md` that constrains how bullets can change.

## Structure

Short behavioral principles organized by theme:

- **Interpretation** — how to read user input (when a question is a question, when a confirmed design isn't a green light).
- **Action discipline** — pre-action thinking, design-fit checks, research habits, deciding by reasons.
- **Verification** — checking claims and work, and fixing causes, not symptoms.
- **Collaboration** — where knowledge lives (memory boundaries).
- **Writing** — word choice, voice, and when to use tables.

Each principle reads as a short list of concrete behaviors. New bullets can be added under the principle they belong to.

## Setup

Symlink `~/.claude/CLAUDE.md` to `source.md` in this repo.

## Editing

Edits to `source.md` must conform to [`docs/guardrails.md`](docs/guardrails.md).
