---
name: visualizing
description: Draws text visuals, such as pseudocode, call trees, file trees, diagrams and diff sketches, that display in a terminal and on GitHub. Use when the user asks for a diagram or visual, or when a skill calls for one.
---

Make a point clear with visuals. Skip the preamble and keep prose brief. Pick the smallest view that makes the key point clear.

The same text can reach a terminal, a GitHub page, `gh pr view` or an email notification. Draw every visual as text, which displays in all of them: a fenced code block, a `diff` or a table. Mermaid, HTML, images and SVG don't display in a terminal.

- Show logic or an algorithm as pseudocode:

```text
on(save)
  if content is unchanged
    return cached result
  write new content
  return fresh result
```

- Show runtime control flow as a call tree:

```text
submitForm
  createSession
    persistPrompt
    launchAgent
  navigateToSession
```

- Show UI structure as a component tree, including state and module boundaries that matter:

```tsx
<SessionPage> (apps/example/src/routes/session.tsx)
  useSessionEvents()
  <SessionToolbar>
    <RunSkillButton> (packages/ui)
```

- Show file responsibility or a broad refactor as a shallow file tree:

```text
src/
├── commands/       # parses user actions
├── sessions/       # owns session state
└── transport/      # sends API requests
```

- Show component interaction, control flow, or data flow as a text diagram, with boxes and arrows for structure and lanes for sequences:

```text
User                   UI                        Daemon
  │                     │                           │
  │── choose command ──▶│                           │
  │                     │── send expanded prompt ──▶│
  │                     │◀───── stream result ──────│
```

- Use `diff` when the point is what changes and the surrounding shape already exists. Match the diff shape to the topic.

For a component change:

```diff
 <SessionPage>
   useSessionEvents()
   <SessionToolbar>
+    <RunSkillButton />
   <SessionTimeline>
+    <SkillResultCard />
```

For a file-layout change:

```diff
 src/
 ├── commands/
+│   └── show-me.ts       # expands the slash command
 ├── sessions/
-└── transport.ts
+└── transport/
+    ├── client.ts
+    └── stream.ts
```

For a call-tree or call-stack change:

```diff
 submitForm
   createSession
     persistPrompt
+    expandSkillMention
     launchAgent
-  navigateToSession
+  navigateToSession
+    subscribeToEvents
```

For a state or control-flow change:

```diff
 on(save)
-  write content
+  if content is unchanged
+    return cached result
+  write new content
+  invalidate cache
```

- Show the whole block when most of it is new, when omitted context would hide ownership or order, or when the user needs a copyable target shape:

```ts
function expandSkill(command: string): string {
  const skillName = command.slice(1)
  return `use the ${skillName} skill`
}
```

- Show a visual UI or layout as a text wireframe, a state comparison as a table or a `diff`, and split a concept too dense for one diagram into several small ones.

### guidance

Place each visual next to the short text it supports. Keep only the calls, files, props, states, and boundaries needed for the point at hand.

You may use one of these, you may use several, it is unlikely you will use all of them. Use your judgement and don't overwhelm the reader.
