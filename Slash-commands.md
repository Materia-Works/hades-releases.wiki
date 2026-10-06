Slash commands are shortcuts you type at the prompt. Commands starting with `/` are recognized by hades or your assistant provider. Some need the assistant on; others always work.

## Shell-side commands (always available)

These commands work at the shell prompt even when the assistant is off.

| Command | What it does |
|---|---|
| `/help`, `/h` | Lists all available commands in three groups: hades, the active provider (like "claude (12)"), and your aliases. Header: "Commands — type / to complete inline:" |
| `/alias` | Add, remove, or list shell aliases. `/alias <name> <cmd>` adds; `/alias -r <name>` removes; bare `/alias` lists all. Aliases live in `~/.hades/aliases.conf` and reload live. |
| `/update` | Check for a new hades release. Prints "Checking for updates…" or "An update check is already in progress." Results show in the focused pane as a note. |
| `/edit <path>` | Open a file in the Editor window. Prints an error if the file cannot be opened. |
| `/split`, `/vsplit` | Split the focused pane side by side, like ⌘D. |
| `/hsplit` | Split the focused pane stacked, like ⌘⇧D. |

### Alias syntax

Typing `/<name>` at the prompt runs the saved command, with any trailing text appended. For example, if you saved `/mygrep = grep -r`, then typing `/mygrep pattern file` becomes `grep -r pattern file`.

## Assistant-side commands (need "Enable assistant" on)

These commands need the assistant enabled in Settings › Assistant. With the assistant off, hades does not handle them, so the shell sees them.

| Command | What it does |
|---|---|
| `/context` | Shows the context card — how full this pane's thread is and of what. |
| `/handoff [focus]` | Hand off the thread to a fresh session now, optionally keeping `<focus>` in mind. |
| `/compact` | Alias of `/handoff`. |
| `/provider [word]` | Set the assistant provider for this pane. Word: `claude`, `codex`, `local`, `apple`, or bare to pick from a menu. |
| `/model [id]` | Set the model for this pane. Id like `sonnet-5`, or bare to pick. Refused for Apple FM. |
| `/effort [level]` | Set the effort level for this pane. Level like `high`, or bare to pick. Local and Apple FM have no levels. |
| `/resume [all\|n]` | Continue a saved thread. Bare to open the picker, `/resume all` to group by project, `/resume <n>` to resume row n (1-based). |
| `/bg <cmd>` | Run a shell command in the background. See [Background tasks](Background-tasks). |
| `/bg cancel <n>` | Stop a background task. |
| `/bg` | List running and finished background tasks. |
| `/minos [on\|off\|<request>]` | Turn Minos mode on or off, or send a request to the planner. Works in any pane; the Settings › Assistant › "Minos mode" switch only decides whether new panes start in Minos mode. Needs Claude as the pane's provider. See [Minos mode](Minos-mode). |
| `/plan` | Alias of `/minos`. |
| `/new` | Save the current thread and start a fresh one on this pane. |
| `/rename [title]` | Set a custom name for this thread, or show the current one. |

### Provider commands pass through

If the assistant is on, a `/word …` line matching one of your provider's own commands runs as a turn inside the thread. The reply renders like any other.

**Claude Code** loads commands from `<project>/.claude/commands/` and skills from `<project>/.claude/skills/`. It also pulls from your config folder and enabled plugins. Installed built-ins are added by the CLI in the background. Results are cached for 30 seconds.

**Codex** loads prompts from `~/.codex/prompts/` plus skills. A Codex skill is sent as "Use the <name> skill at <path>." plus any arguments, not as a raw slash command.

**Local and Apple FM** have no commands.

### Name collisions

If a provider command shares a name with a hades command, prefix it: `claude:<name>` or `codex:<name>`.

## How hades matches commands

- A line starting with `/` is command-shaped only if the first word has no further `/`. The path `/usr/bin/python` stays a shell path.
- The shell-side commands (`/help`, `/alias`, `/update`, `/edit`, the split commands) are case-insensitive.
- The assistant-side commands are case-sensitive.
- Built-in commands always win over a same-named alias.
- While a full-screen program owns the pane, slash lines pass through to it untouched.
- An unknown command prints: "hades: unknown command: /<word>  (type /help for a list)"

## Queued commands

A slash line typed while a reply is running waits in the queue. It is processed when its turn comes.

## Palette completion

Type `/` in the prompt and start typing a command name to see suggestions. The palette shows hades commands, then the provider's commands, then your aliases. A palette alias row looks like `/name — command`. The palette only triggers on a bare `/word`, before any space.

See also: [The assistant](The-assistant), [Permissions and approvals](Permissions-and-approvals), [Threads context and handoff](Threads-context-and-handoff)
