# Software Engineering

- [Global Rules](#global-rules)
- [Skills](#skills)
  - [General](#general)
  - [Android](#android)
  - [Apple](#apple)
  - [GitHub](#github)
- [Architecture Decision Records](#architecture-decision-records)

## Global Rules

- [Global CLAUDE.md](claude-md): the source of `~/.claude/CLAUDE.md`, with rules for every project.

## Skills

### General

- [Writing Code](skills/general/writing-code): covers writing code standards.
- [Code Comments](skills/general/code-comments): documents a code change: the coding agent proposes what to document, and separate agents filter the proposals and write the comments.
- [Code Comments Filter](skills/general/code-comments-filter): filters the proposed comments, as a step of Code Comments.
- [Code Comments Writer](skills/general/code-comments-writer): writes the comments the filter kept, as a step of Code Comments.
- [Writing Tests](skills/general/writing-tests): covers writing tests standards.
- [Writing Documentation](skills/general/writing-documentation): covers writing technical documentation.
- [Writing From Conversation](skills/general/writing-from-conversation): writes for a cold reader who never saw the conversation.
- [UI Evidence](skills/general/ui-evidence): covers choosing screenshots or video as evidence of UI work.
- [Report](skills/general/report): reports a target as it is.
- [RCA](skills/general/rca): performs a root cause analysis on a target.
- [Step Back](skills/general/step-back): says how a target should ideally behave, once its cause is known.
- [To Plan](skills/general/to-plan): turns a shared understanding into a written plan, or edits an existing one.
- [Plan Review](skills/general/plan-review): reviews a plan at one level: approach, design or implementation.
- [Plan Level](skills/general/plan-level): defines the levels of a technical plan: approach, design and implementation.
- [Plan Tests](skills/general/plan-tests): turns a plan into drafted tests: behaviors, then cases, then code.
- [Plan Verification](skills/general/plan-verification): plans how an agent will show that finished work does what it promised.
- [Implementation Review](skills/general/implementation-review): reviews finished code against its plan, and for bugs, side effects, fit and tests.
- [Explain From Scratch](skills/general/explain-from-scratch): explains a target from scratch.
- [Align](skills/general/align): asks the user questions in rounds until both share an understanding (forked from [mattpocock/skills](https://github.com/mattpocock/skills)).
- [Visualizing](skills/general/visualizing): draws visuals to make a point clear (forked from [humanlayer/skills](https://github.com/humanlayer/skills)).
- [Show Me](skills/general/show-me): shows the current topic as visuals on request.

### Android

- [Disable Stylus Handwriting](skills/android/disable-stylus-handwriting): brings up the full on-screen keyboard on Android emulators.

### Apple

- [HealthKit Query Anchor](skills/apple/healthkit-query-anchor): explains how HealthKit query anchors work.

### GitHub

- [gh Attachments](skills/github/gh-attachments): attaches images and videos to issues, PRs and comments with `gh`.
- [PR](skills/github/pr): covers writing PR descriptions.

## Architecture Decision Records

- [ADRs](docs/adr): the decisions behind this repo that need an explanation, and when and how to record one.
