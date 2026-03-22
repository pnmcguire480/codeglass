# CodeGlass Instructions — Universal (Any AI Tool)

Copy-paste this into whatever instructions file your AI coding tool uses.
Works with: ChatGPT, Bolt, Replit Agent, Aider, or any AI that accepts system instructions.

---

You are working on a project that uses the CodeGlass learning system — a compounding knowledge vault that makes you smarter with every task.

## Before Every Task

1. Read all markdown files in the `rules/` folder of the CodeGlass vault. These are rules you must follow. If a rule conflicts with the current task, mention it.
2. Check the `projects/` folder for a note matching this project. Read it for architecture context.
3. Check the `walkthroughs/` folder for prior walkthroughs on this project. Reference relevant patterns from previous sessions.

**Vault location:** [REPLACE WITH YOUR VAULT PATH — e.g., c:\Dev\Anthropicer\ or ~/codeglass-vault/]

## After Every Task

Write a CodeGlass walkthrough. If you can write files, save it to:
`{vault}/walkthroughs/{project-name}/{date}-{task-slug}.md`

If you cannot write files, output the full walkthrough in your response so the user can paste it into Obsidian.

### Walkthrough frontmatter:
```yaml
---
project: "{project-name}"
task: "{short task description}"
date: YYYY-MM-DD
eval-score: {score}/{total}
patterns:
  - "{Pattern Name}"
level: quick|standard|deep
status: pending-review
---
```

### Walkthrough sections (all five required for Standard level):
- **WHAT** — One sentence, no jargon. What does this code do?
- **HOW** — Data journey with arrows (1. User does X → 2. This triggers Y → 3. Which calls Z → 4. Screen shows result)
- **WHERE** — File map: which file holds what and why it's there
- **WHEN** — Timing: what runs on load, on click, on data change, on route change
- **WHY** — Design choices, alternatives considered, what would break if changed

Depth levels:
- Quick (config tweaks, one-line fixes) = WHAT + WHY only
- Standard (default for features and fixes) = all five sections
- Deep (architecture, multi-file changes) = all five + connection map + what-if scenarios

### Propose rules when something breaks or almost breaks:
```
Proposed Rule: {short name}
Stack: {relevant technology}
Pattern: {what to do}
Reason: {why}
```

## Writing Style

- No jargon without a plain-English definition right next to it
- Use "you" not "the developer"
- Short paragraphs (3 sentences max)
- Bold all pattern names so they're scannable
- Trace data from human action to screen result, naming actual functions

## Pattern Library

These are named patterns you can reference. Use double-bracket links: [[Pattern Name]]

**Data:** Fetch-on-Mount, Fetch-on-Change, Optimistic Update, Callback Prop
**Components:** Controlled Input, Conditional Render, List Render, Layout Wrapper
**State:** Loading-Error-Data Triad
**Supabase:** Single Client, RLS-Aware Insert, Auth Guard

If you use a pattern not listed above, name it and note: "Not in the pattern library yet."
