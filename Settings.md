Open Settings with ⌘, or choose "Settings…" from the Hades menu.

All settings are saved immediately to `~/.hades/hades.json`.

## General tab

| Setting | What it does | Default |
|---|---|---|
| Restore last session | Reopen tabs & panes on launch. | On |
| Default shell | Choose which shell (`/bin/zsh`, `/bin/bash`, or `/bin/fish`) to use in new panes. When no shell is chosen, your system shell is used. | Not set (the picker shows zsh) |
| New tab opens in | New tabs open in the same folder as the current pane, or in your starting directory. | Same directory |
| Confirm before quit | Show "Quit Hades?" when you press ⌘Q. | On |
| Check for updates at launch | Check once when hades starts. If a newer release exists, the focused pane shows a "hades X available" note with an install pill; otherwise nothing appears. To check yourself, run `/update` or use Hades › "Check for Updates…". | On |
| Syntax-highlight file output | Colour `cat`, `head`, `tail` and `git show` output. | Off |
| Syntax-highlight the command line | Colour strings, flags and the first word as you type. | On |
| Diagnostic logging | Write performance diagnostics to `~/Library/Logs/Hades/diagnostics.log`. Also available with `/debug`. | Off |
| Show Editor from any app | Global hotkey. Click to record a key combination (modifier + letter or digit), or clear it. | ⇧⌥⌘N |
| Copy on selection | Auto-copy when you finish a drag, double-click, or triple-click selection. | Off |
| Starting directory | Used for new shells unless a split or "Same directory" supplies a folder; has a "Choose…" button. A missing folder falls back to home. | Home |
| Show pull requests on the branch chip | Display open pull requests in the branch switcher (requires `gh` CLI). | On |

## Appearance tab

![The five built-in themes](images/themes.png)

**Theme**. Choose a built-in colour scheme: Ember, Asphodel, Styx, Hellfire, or Persephone (default). Or create a **Custom** theme and edit its 20 colours one by one in the macOS Colors panel.

**Font**. Select from JetBrains Mono (default), Fira Code, Source Code Pro, IBM Plex Mono, Hack, plus SF Mono, Menlo, Monaco, Courier New and PT Mono if installed on your Mac.

**Font size**. Adjust from 9 to 28 points.

**Cursor**. Choose Block (default), Bar, or Line.

**Glass window**. When on, the window has a blurred glass effect. When off, Blur radius and Window opacity are disabled.

**Tint strength** (Glass only). Adjust the window tint from 0 to 1.

**Blur radius** (Glass only). Adjust blur from 0 to 60.

**Window opacity** (Glass only). Adjust transparency from 20% to 100%.

## Assistant tab

### Providers

**Enable assistant** toggle. This controls whether the assistant is available. When off, your questions go to the shell instead.

Choose a provider: **Local** (a model you run on your own machine), **Claude Code** (via the `claude` CLI), **Codex** (via the `codex` CLI), or **Apple FM** (Apple's on-device model).

Each provider has its own fields:
- **Local:** Server URL (default `http://localhost:1234/v1`), an optional API key (stored in the macOS Keychain, never in `hades.json`), and a model name. A status line shows "connected · N models" or "server not reachable".
- **Claude Code:** Model picker, account (config directory) selector, and effort level. Status shows your sign-in state. "Keep the assistant ready" (Claude only) sets how long the assistant stays ready after the last reply and the last background agent: Immediately, or 5, 10 (default), 30 or 60 minutes.
- **Codex:** Model picker, effort level, and login status.
- **Apple FM:** Fixed to the on-device model, chat only (no tools).

### Assistant capabilities

**Capabilities.** Choose what the assistant can do:
- **Full:** MCP + skills + tools.
- **Limited:** Skills and tools, MCP off.
- **Chat only:** Conversation, no tools.

**Permission mode.** Choose how the assistant gets approval to edit files or run commands:
- **Ask first** (default): Reads run; everything else asks.
- **Allow edits:** Runs file edits without asking, asks for commands.
- **Auto:** Uses a classifier to decide (Claude only).
- **Full access:** Everything runs without asking. Only new panes inherit this mode.

**Attachment cards.** Choose how file attachments display:
- **Tiles:** Thumbnails only.
- **Chips:** Name and small thumbnail side by side.

**Enable Hades sight.** When on, the assistant can read your terminal when it asks. It sees panes, the last command, the screen, and your selection. Every tool read appears as a row in the reply. The last command's output (up to 80 lines) is also pasted into every question, for any provider. Recognized secrets in it are masked, both in the assistant's tools and in the automatic paste.

**Keep a local corrections log.** Append hatch usage to `~/.hades/corrections.jsonl`. Never sent anywhere.

**Resumed threads keep session grants.** When off (default), a thread resumed with `/resume` starts with no "yes for this session" approvals.

### Plan mode

**Minos mode** toggle. When on, new panes start in Minos mode (planning and judging mode). The `/minos` command requires this to be on.

**Pre-approve milestones.** Available only in **Full access** mode. When on, milestones after the first start automatically without waiting for your approval.

**Shade worker.** Choose which provider runs the actual typing: Local (default), Codex, or Claude Code.

**Model.** The model the Shade worker uses. Empty means the provider's default. A Local worker must have a model set.

## Autocomplete tab

**Enable autocomplete.** Toggle command suggestions as you type.

Choose an autocomplete provider:
- **Cerberus** (default): Hades' built-in model, trained for macOS shell. On-device, no network. Status shows "Model ready", "Model not downloaded", or "Download failed". Click **Download model** to get it (~0.9 GB).
- **Local:** Your own model server. Server URL and API key fields appear here (or on the Assistant tab if Local is also your assistant provider).
- **Apple FM:** Apple's on-device model — fastest option, lowest accuracy. Shown only when your Mac reports it available.

## Commands tab

**Command aliases.** Manage your `/name` shortcuts for frequently used commands. Click the "Reveal" link to open `~/.hades/aliases.conf` in Finder and edit it by hand, or use `/alias` in the prompt to add and remove aliases.

**Commands.** A list of available commands:
- `/alias` — manage aliases
- `/edit` — open a file in the Editor
- `/help` — list all commands
- `/new` — start a fresh thread
- `/rename` — name this thread
- `/update` — check for app updates

See [Slash commands](Slash-commands) for the full list and descriptions.

## Notifications tab

| Setting | What it does | Default |
|---|---|---|
| Notifications | Master toggle for all notifications. | On |
| Terminal pane rings the bell | Notify when a pane rings BEL (an interactive program beep). | On |
| Notify after | Only notify for a command or assistant reply that took at least this many seconds (3 to 120). | 10 seconds |

Turning "Notifications" off stops all notifications. Turning off only "Terminal pane rings the bell" stops bell notifications. Raising "Notify after" to 120 seconds suppresses short command and reply notifications.

If macOS denies notification permission, the row shows "Off in System Settings — hades can't post notifications until allowed there." with an "Open System Settings" link.

See also: [Notifications](Notifications), [Your data and privacy](Your-data-and-privacy)
