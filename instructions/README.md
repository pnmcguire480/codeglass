# Which Instructions File Do I Use?

Pick the one that matches your AI coding tool. Copy its contents into the file your tool reads.

| AI Tool | Instructions File | Paste Into |
|---------|------------------|------------|
| **Claude Code** | `claude-code.md` | Your project's `CLAUDE.md` |
| **Cursor** | `cursor.md` | Your project's `.cursorrules` |
| **GitHub Copilot** | `copilot.md` | Your project's `.github/copilot-instructions.md` |
| **Windsurf** | `windsurf.md` | Your project's `.windsurfrules` |
| **Everything else** (ChatGPT, Bolt, Replit, Aider, etc.) | `generic.md` | Your tool's system prompt or instructions file |

## What about the vault path?

The `generic.md` file has a placeholder for the vault path. Replace it with your actual path:
- Windows: `c:\Dev\Anthropicer\` (or wherever you put the vault)
- Mac/Linux: `~/codeglass-vault/` (or wherever you put the vault)

The other files already use `c:\Dev\Anthropicer\` — update if your vault is somewhere else.

## What do these instructions do?

They tell your AI coding tool to:
1. **Read rules** from the vault before coding (so it doesn't repeat past mistakes)
2. **Write a walkthrough** after coding (so you understand what was built)
3. **Propose new rules** when something breaks (so the system learns)

That's it. Same loop, every tool, every session. The knowledge compounds.
