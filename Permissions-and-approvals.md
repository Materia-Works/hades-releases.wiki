![You decide what the assistant may do](images/feature-approvals.png)

The assistant operates under a permission mode that controls what it can do without asking. You can change modes live, approve specific actions for this session, and protect sensitive config from edits.

## Capabilities

Settings › Assistant has a "Capabilities" section with three levels that control what kinds of actions the assistant can perform:

| Level | What it allows |
|---|---|
| **Full** | MCP servers, skills, and tools. This is the default. |
| **Limited** | Skills and tools, but MCP servers are off. |
| **Chat only** | Conversation, no tools. For Claude Code, slash commands are also disabled. |

For Claude Code, you get an explicit list of tools: Read, Glob, Grep, Edit, Write, NotebookEdit, Bash, WebFetch, WebSearch, Agent, SendMessage, and TodoWrite.

For Codex, Limited and Chat only both run in a read-only sandbox, and Settings notes this: "Codex: Limited and Chat only are read-only".

Chat only wins over any permission mode.

## Permission modes

Settings › Assistant has a "Permission mode" picker with four options. The mode controls what runs automatically and what asks first.

| Mode | Chip text | What it allows without asking |
|---|---|---|
| **Ask first** | "⛨ ask first" | Reads run; everything else asks. This is the default. |
| **Allow edits** | "⛨ edits" | File edits run without asking; commands ask. |
| **Auto** | "⛨ auto" | A classifier decides; risky actions are refused. Claude Code only. |
| **Full access** | "⛨ full access" | Everything runs; nothing asks. |

Auto is only available for Claude Code. For other providers, the Auto pill in Settings is greyed out.

If a model can't do Auto, the pane falls back and shows "auto · not available … auto isn't available for this model; running in <mode>".

## Switching live: the permission chip

The permission chip sits on the prompt's chip line, right after the model chip. It shows only for Claude Code, Codex, or Local with Capabilities set to Full or Limited. It is hidden in Minos mode and always hidden for Chat only or Apple FM.

**Click the chip** to open the menu headed "permission mode · this pane". The menu lists Ask first, Allow edits, and (for Claude Code only) Auto. The current mode is marked "current". Full access never appears in the menu because only Settings can set it.

**Shift-Tab (⇧⇥) cycles** through the modes. On Claude Code it runs: Ask first → Allow edits → Auto → Ask first. On Codex it alternates: Ask first ↔ Allow edits. From Full access, it steps down to Ask first. It works with text in the prompt and does nothing when the chip is hidden or a program owns the pane.

**Switching during a reply:** a live Claude process is told to switch, and the chip shows the mode the process confirmed, not the one you requested. A refusal shows "<mode> · not switched". Codex takes the new mode at its next launch.

**Per-pane scope:** each pane's mode is set from the Settings default at its first message. Later Settings changes only reach new panes.

**Full access:** only Settings can set it. A resumed thread saved in Full access never loosens unless Settings is still on Full access.

## Approval cards

When the assistant needs your approval, a card appears showing what it wants to do. Examples: "wants to edit <file>", "wants to write <file>", "wants to run <command>", "wants to use <tool>".

The card shows a diff for file changes, or the command text capped at 12 lines per side with "… N more lines".

Three answers and a hint line at the bottom: `1 · 2 · 3   esc = No`.

1. **"Yes"** — approve this action.
2. **"Yes, for this session"** — approve it for this session (see the rules below).
3. **"No, tell it what to do instead"** — refuse, and tell the assistant what to do instead.

Press the digit, or use ←/→ arrows to move the highlight, then ⏎. esc is always "No".

Keys work only while the prompt line is empty. Typing `git log -3` while a card is up does not answer the card.

While a card is up, the chip shows "waiting for your answer".

### "Yes, for this session" rules

When you answer with option 2 on a shell command, that answer covers the command's first word. A compound command (with `&&`, `|`, `;`, or a second line) is approved only as its exact text.

Session grants are dropped when you run `/new`. A thread resumed with `/resume` starts with no grants unless Settings › Assistant › "Resumed threads keep session grants" is on (it is off by default).

## What is always protected

### Config files (Claude Code only)

In Ask first, Allow edits and Auto, Claude Code is launched with edits blocked on its config folder and related folders. Blocked names include: `settings.json`, `settings.local.json`, `CLAUDE.md`, `hooks`, `skills`, `agents`, `commands`, `plugins`, `keybindings.json`, `.credentials.json`, `.config.json`, `rules` and others. The same applies to folders those entries link to, like `~/.claude-shared`, and to the project's own `.claude/` folder.

If the config folder can't be protected, the assistant is not launched.

### Memory saves

Claude's own automatic memory saves are deliberately left writable, so the fence does not block them.

### Full access exception

The fence does not apply in Full access. That mode launches Claude with permission checks bypassed and no denials.

### Permission-prompt outage

If the permission-prompt connection can't start, Full access degrades to the fenced Allow-edits behaviour.

## Approval defaults

The Capabilities default is Full when the setting is absent.

The permission mode default is Ask first when absent or unrecognized.

See also: [The assistant](The-assistant), [Threads context and handoff](Threads-context-and-handoff), [Slash commands](Slash-commands)
