![The assistant works in your terminal](images/feature-assistant.png)

The assistant helps you chat, explain output and fix errors. It runs in each pane and can read the terminal when you ask it to.

## Choosing a provider

Four providers exist, each with different requirements. The Settings window shows them in this order: Local, Claude Code, Codex, and Apple FM. Every pane can have its own provider, or you can use the Settings default.

| Provider | What you need |
|---|---|
| **Local** | An OpenAI-compatible chat server on your own machine or Tailscale network. The default URL is `http://localhost:1234/v1`. An API key is optional. A hostname other than `localhost` is refused; only loopback and Tailscale addresses work. |
| **Claude Code** | The `claude` command-line tool on your path, and you must be signed in to Claude. hades looks for it in `~/.local/bin`, `/opt/homebrew/bin`, `/usr/local/bin` and `/usr/bin`. |
| **Codex** | The `codex` command-line tool found the same way. You must be logged in (`codex login`). |
| **Apple FM** | Apple's `fm` tool (run `fm serve`). This is an on-device model and conversation only — it does not run tools. |

Settings shows a status line under each provider's name: the version and login status, or "server not reachable" for Local, "connected · N models" when it works.

The local-only rule: if you set up Local, it must be on your own machine or your Tailscale network. The assistant only talks to servers you run, so any other hostname is refused.

### Attachments

You can attach images or documents to a question. Attachments work only with Claude Code and Codex. With Local or Apple FM, the assistant says "attachments need Claude or Codex".

## Models and effort

### Choosing a model

Settings has a "Model" dropdown per provider:

- **Claude Code** offers "Default", plus every model id found in your installed `claude` binary, plus "Custom…" to type a custom id.
- **Codex** shows its default, plus models from its catalogue, plus "Custom…".
- **Local** lists every model your server offers.
- **Apple FM** shows "system (on-device)" — the only choice.

### Effort

Claude Code and Codex have an "Effort" slider. "Default" lets the CLI choose.

- **Claude Code:** low, medium, high, xhigh, max.
- **Codex:** none, minimal, low, medium, high, xhigh, max.

Local and Apple FM have no effort levels.

There is a separate "Keep the assistant ready" setting for Claude Code only, with options Immediately, 5, 10, 30 or 60 minutes. After the last reply and the last background agent, the assistant stays ready this long. The default is 10 minutes.

### Per-pane overrides: /provider, /model, /effort

You can change the provider, model and effort for one pane without changing Settings. These commands override the defaults for that pane only, starting from the next message.

**`/provider [word]`** — sets the provider for this pane.

- Typing `/provider` alone opens a picker showing the current setting, marked "settings" or "this pane". Press ⏎ to pick or esc to close.
- With a word, type `/provider claude`, `/provider codex`, `/provider local` or `/provider apple`. The word `default` clears the override.
- Any other word is refused with "/provider takes one of claude · codex · local · apple, or default".

**`/model [id]`** — sets the model.

- Typing `/model` alone opens a picker.
- With an id like `/model sonnet-5`, it is set for this pane. An id is letters, digits, `-`, `.` or `_`.
- For Apple FM it is refused: "apple has no model to pick".

**`/effort [level]`** — sets the effort level.

- Typing `/effort` alone opens a picker.
- With a level like `/effort high`, it is set for this pane.
- Local and Apple FM reject effort: "<provider> has no effort levels".

The word `default` clears an override. When you switch the provider on this pane, its model and effort overrides are cleared too.

While a background agent is running in this pane, switching provider, model or effort first opens a "leave" panel to confirm. Switching ends that agent's process.

### Claude account (config directory)

For Claude Code only, Settings has "Claude account (config directory)". It is a global Settings choice; there is no per-pane account switch. Options are "Auto (~/.claude)", every folder under your home that looks like a Claude config (`~/.claude-*` or `~/.config/claude*`), and any previously saved folder. The resolution order when "Auto" is selected: your saved choice, the `CLAUDE_CONFIG_DIR` environment variable, then `~/.claude`.

## Permissions and approvals

See [Permissions and approvals](Permissions-and-approvals) for full details.

## Asking a question

With the assistant on, hades decides whether a line you type goes to the shell or the assistant; lines starting with `/` are never classified. Pressing ⌘⇧K with text in the prompt always sends it to the assistant. What the assistant can read of the terminal depends on "Enable Hades sight" in Settings.

With "Enable Hades sight" on, the last finished command (up to 80 lines of output, 8,000 characters from the end) is automatically pasted into your question for any provider. A command you stopped with ^C or an empty Enter is not pasted. Claude Code and Codex also get tools to read the panes, screen, and selection themselves. For Local and Apple FM, you only get the pasted command.

**Privacy note:** that automatic paste goes to whichever provider you use. Recognized secrets in it (tokens, keys, passwords in URLs) are masked first, but masking only catches known shapes. To stop the paste, turn "Enable Hades sight" off.

The assistant is told to read the terminal "before answering" when you mention something you see there.

## Reading replies

Replies are formatted Markdown. The assistant shows headings, bullets, quotes, bold, italic, inline code, and links like `[text](url)`. GitHub pull-request and release URLs show as short chips like `#905` or `release 1.0.16`.

### Code cards

Fenced code appears as a tinted card. The top-right shows the language, a "use" button and a "⧉" copy button.

- **"use"** appears only for a single-line shell command. It puts the command on your prompt line but never runs it. A leading `$ ` is stripped. Undo with ⌘Z right after.
- **"⧉ copy"** appears only for a block with a language tag.

### Ask cards

When a reply needs a decision, Claude Code and Codex can end it with an Ask card labelled "Your call", with up to four clickable answers plus "other…". Click an answer to send it as your reply. "other…" focuses the prompt, and your next line is the answer, whatever it looks like. While the Ask is live the chip says "● waiting for you". Once you reply, the buttons dim.

### File cards

File cards appear for files the assistant writes or changes. The heading names the action: "FILE CREATED", "FILE CHANGED", "FILE WRITTEN", "DOCUMENT WRITTEN" and others. Each card shows a preview, the file name, and either "✓ passes", "× fails · exit N" or "not run", plus buttons.

- **"Open"** opens the file in the Editor window.
- **"Reveal"** shows it in Finder.
- **"Save…"** opens a save dialog (for non-text files).
- **"Diff"** shows the changes if the file is unchanged since delivery.
- **"Revert"** restores only if the file is still unchanged.
- **"Read failure"** opens the failure output in an editor tab.
- **"Try it"** fills your prompt with the suggested command.

### Image cards

The assistant can generate images with Codex. Click **"Open"**, **"Save…"**, **"Copy"** or **"Use as reference"**. While it renders, there is an **"Interrupt"** button.

### Tool rows

When the assistant runs a tool, a row appears: `❯ Read file.rs ⎿ 212 lines`. Tool rows are folded by default; click to unfold and see the output, capped at 40 lines. Edit calls show the diff when unfolded.

Three or more tools in a row fold under one header: `❯ 9 tool calls  Read 6 · Bash 3 ⎿ done`.

### Recaps

A finished reply ends with a dim recap line: `recap · 14 lines · 3 tool calls · 8.4k tokens`. Failed and interrupted replies show "failed" or "interrupted". Below the recap, a line shows files changed and linked PRs or releases.

## Queued messages

You can keep typing while a reply is running. Your line waits as a "queued" row and is sent when the turn ends. Click its text to pull it back into your prompt (only when empty). ↑ on an empty prompt pulls back the last queued line. ⌫ cancels it. Each row has a ✕ button.

Queued lines carry their attachments.

## Interrupting with esc

Esc stops a running reply. The recap shows "interrupted". While a permission card is up, esc answers "No" instead. On an empty prompt, esc also drops pending attachments after checking for an interrupt.

If no reply is running but your message still sits as "queued" and nothing happens, the assistant is stuck waiting for something that will not come. Press esc: hades stops waiting and sends your queued message right away. The assistant keeps its conversation and any background agents keep running.

esc does not stop background agents.

## Background agents

Background agents run in this pane while you continue working. A cyan **agents chip** appears after the model chip when something runs or has an unread result. Labels like `⠋ 2 agents · 1 shell` or `✓ 1 done`.

Click the chip to open a panel showing each agent or shell task:

- A dot shows status: green running, dim done, red failed or stopped.
- The description shows elapsed time, tool calls made, and the last step.
- The right tag is the agent type or "shell".
- ↵ or a click on a row jumps to the agent's line in the pane. The "open in editor" pill on that line opens the transcript.
- ⌫ stops a running agent.

The footer shows how many are running and done.

Agent lines in the pane update in place: `● agent · title · elapsed · N tool calls · last step`. A failed or stopped agent shows a "⇥ resume it" pill.

## The assistant chip

The assistant chip sits on the prompt's chip line. It shows the short model name, like `sonnet-5`, or just the provider name if no model is set.

When a pane has a thread with context, the chip shows: `sonnet-5 ▮▮▯▯▯ 42% · 84k` (a five-cell bar, percentage and token count). The bar turns yellow above 70% and red above 85%. Token window sizes: Claude 1M or 200k depending on model, Apple 4K, Codex as reported, Local unknown.

On a narrow pane, the token count drops off first, then the percentage, then the bar. The model name always stays.

During a reply, the chip becomes a status line: `⠋ Forging · 12s · 2 tool calls · 1 queued · esc to interrupt`. The verb is one of Forging, Tempering, Quenching, Stoking, Descending or Ferrying, or Summoning while a subagent runs.

If the reply holds a live Ask, the chip shows " · ● waiting for you".

### The chip's menu

Right-click or click the chip to open a menu:

- **"Model…"** — the model picker for this pane.
- **"Context usage"** — shows the `/context` block.
- **"Hand off"** — starts a fresh session seeded with this one's handoff.
- **"Resume a thread…"** — continue a saved thread of this project.

"Context usage" and "Hand off" are greyed until the pane has a thread.

## What the assistant can see of the terminal

With "Enable Hades sight" on in Settings, the assistant can read:

- **Claude Code and Codex** get on-demand tools to read the panes, the last command, the history, the screen, the selection, and background tasks. Every tool read shows as a row in the reply.
- **Local and Apple FM** get only the last command pasted into your question.
- **Off or Chat only** — the assistant sees nothing.

Every sight-tool reply is checked for secrets, and recognized ones are masked. A reply that still carries one is refused. The automatic paste of the last command, and the Explain, Fix and "Ask about this" actions on a block, are masked the same way.

If you click "Ask about this" on a command block, that block's command, exit code, and output attach to your question regardless of the sight toggle.

Tool reads are scoped to the current tab. Reading another pane needs an explicit pane id, and the tool row shows it.

See also: [Threads context and handoff](Threads-context-and-handoff), [Permissions and approvals](Permissions-and-approvals), [Slash commands](Slash-commands)
