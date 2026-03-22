---
pinned: true
---

# Welcome to CodeGlass

You just downloaded your learning vault. Three steps to get running.

---

## Step 1: Install Two Plugins (2 minutes)

Open Obsidian Settings (gear icon, bottom-left) > Community Plugins > Browse.

**Search for "Dataview"** — click Install, then Enable.
This powers the live dashboards and tables throughout the vault.

**Search for "Templater"** — click Install, then Enable.
In Templater settings, set "Template folder location" to `.templates`.

That's it for plugins. Everything else is optional.

---

## Step 2: Connect Your AI Tool (1 minute)

Open the `instructions/` folder in this vault. Find your AI tool:

| Your Tool | Open This File | Paste Into |
|-----------|---------------|------------|
| Claude Code | `instructions/claude-code.md` | Your project's `CLAUDE.md` |
| Cursor | `instructions/cursor.md` | Your project's `.cursorrules` |
| GitHub Copilot | `instructions/copilot.md` | `.github/copilot-instructions.md` |
| Windsurf | `instructions/windsurf.md` | Your project's `.windsurfrules` |
| Anything else | `instructions/generic.md` | Your tool's instructions/system prompt |

Copy the contents. Paste it into your project. Done.

---

## Step 3: Start Coding

Open your AI tool in your project and ask it to build something. It will:
1. Read any rules from this vault (none yet — they'll grow)
2. Write your code
3. Write a walkthrough explaining what it built

Look in `walkthroughs/` — your first walkthrough is there. Open it. Read it. That's CodeGlass working.

---

## What Now?

- **Open [[Home]]** — your dashboard. It auto-populates as walkthroughs accumulate.
- **Browse [[Pattern Library]]** — 12 named patterns with plain-English analogies. Your AI will reference these in walkthroughs.
- **Check `walkthroughs/examples/`** — 5 pre-built examples showing what good walkthroughs look like.

As you use the system, you'll discover Level Up notes that introduce more advanced features when you're ready for them.

---

## The Loop (Why This Works)

```
You ask your AI to code something
        |
Your AI reads the rules first (starts smarter each time)
        |
Your AI generates code + writes a walkthrough
        |
You read the walkthrough, ask questions if unclear
        |
If something broke: AI proposes a new rule
        |
You promote it to the rules folder
        |
Next session starts even smarter
```

Every session compounds. Your AI never forgets a lesson. Neither do you.
