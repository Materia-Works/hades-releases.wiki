![One prompt for commands and questions](images/feature-prompt.png)

The input row is where you type commands and questions. It reads `hades ❯` followed by your text, with a grey hint "Run a command or ask…" when empty.

## Typing and moving the cursor

The cursor is a block, bar, or underline (choose its shape in Settings › Appearance › "Cursor"). It blinks and sits over the grey completion text that hades suggests as you type.

Use arrow keys to move the cursor left and right. Home and End go to the start or end of the current line. With Shift held, arrow keys extend the selection instead of moving. ⌘← and ⌘→ jump to the line start or end (⇧ extends). ⌥← and ⌥→ move by word. Double-click a word to select it, or click-drag to select any span. Triple-click selects the whole line.

When you select text, ⌘C copies it. ⌘X cuts it. Typing replaces a selection. ⌘⌫ clears the whole line. Esc drops the selection. ⌘A selects the entire line.

The row shows up to 16 lines. When you paste or type longer text, only the bottom 16 lines are visible.

## Multi-line input

Press ⇧⏎ or ⌥⏎ to insert a new line in the middle of your text. Press plain ⏎ to submit the whole text as one entry—everything goes to the shell or assistant in one go, even if it spans multiple lines.

When you paste multi-line text, it lands in the row with its line breaks intact. Use ↑ and ↓ to move between lines in multi-line input. History recall (↑ to go older, ↓ to go newer) only happens when you're on the first or last line.

## How a line is routed

When you press ⏎, hades decides whether your text goes to the shell or the assistant. It checks in this order, and the first match wins:

1. If you're answering an assistant card's "other…" prompt, the line is your answer.
2. If the line starts with `/`, it's a hades slash command (like `/new`, `/resume`, `/minos`). The assistant must be on.
3. If you've attached files, the line goes to the assistant as a question, whatever it looks like. An empty line with attachments just holds ⏎ until you add text.
4. The classifier runs (only when the assistant is on). It reads the first word and the whole line and guesses your intent:
   - Empty lines go to the shell.
   - Lines starting or ending with `?` go to the assistant.
   - After the assistant asks you a question, a short reply (up to 4 words, no shell syntax) is treated as your answer.
   - First words like "what", "why", "how", "explain", "write", "create" go to the assistant—unless that word is also a shell builtin followed by arguments, in which case it runs as a command.
   - Paths, `=`, `|`, or `>` as the first word go to the shell.
   - A known command (builtin or program on PATH) followed by ordinary prose (3+ words with common words like "the" or "of") goes to the assistant as "unsure."
   - A known command with no prose goes to the shell.
   - An unknown first word goes to the assistant as "unsure."
5. Everything else runs in the shell.

hades knows your shell's aliases and functions, so they count as known commands.

The `/help`, `/alias`, `/update`, and `/edit` commands are answered by hades. Unknown `/word` prints `hades: unknown command: /word  (type /help for a list)`.

## Re-routing a wrong guess

When the assistant takes a line it was unsure about, a row appears below it: "⚚ read as a question   ⇥ run as command". Press Tab (or click the chip) to run that line in the shell instead.

When a command exits with status 127 ("command not found"), a row appears: "✦ command not found   ⇥ ask the assistant instead". Tab (or click) sends the line to the assistant.

Pressing ⏎ again, whatever you type, switches off that re-route row.

To force the assistant when you're unsure, press ⌘⇧K with text in the row. On an empty row, ⌘⇧K starts a new thread.

## History

hades saves every line you submit—shell commands, questions, and slash commands—to `~/.hades/history.jsonl` (mode 0600). It keeps the newest 5,000 entries and compacts the file when it grows too large. The history is replayed when you launch.

Press ↑ to step back to older entries and ↓ to go forward. Past the newest entry, the row goes blank. A recalled line doesn't open the suggestion popup until you edit it.

## The suggestion popup

As you type, a popup opens showing up to 10 suggestions (folders show their complete contents). Groups appear in this order:

1. "assistant" (the on-device Cerberus model or your Local provider, if autocomplete is on)
2. "history" (earlier lines starting with what you typed)
3. "hades" (slash commands and your aliases)
4. your provider's name (workflow commands)
5. "commands" (programs on PATH)
6. "paths" (folders first, from the pane's current folder)

Program names are only offered for the first word. When you type `git` or `git c`, the popup shows subcommands ranked by your history, then built-in suggestions for git, brew, docker, npm, cargo, gh, kubectl and others, then tldr data. Accepting a command with a filled-in form (like `git commit -m ""`) puts the caret between the quotes.

Paths use the pane's folder. `cd` offers only folders. Type `cd ` alone to list the subfolders. Accepting a folder reopens the list inside it. No paths appear for SSH or before the first prompt.

Cerberus (the on-device model) runs only when quick sources find nothing, or when you type something that reads like a sentence and is at least 8 characters. Cerberus never runs commands, only suggests them. Each keystroke cancels the previous request.

Press ↑ or ↓ to move through suggestions and wrap around. Tab, or → when the caret is at the end, accepts the highlighted row. Esc dismisses the popup (it reopens when you type). ⏎ does not accept a suggestion—it submits what you typed. Clicking a row accepts it into the input row without running it.

The inline grey completion (the first suggestion's remainder faintly after the caret) appears only when the caret is at the end.

The footer says "⇥ accept · ↑↓ move · esc close".

## The chips row

Below the prompt sits a row of chips. Each shows a detail about your current pane and offers a quick menu:

**Folder chip.** Shows a shortened folder path. Click it (or press ⌘⇧P) to open the folder list. The list has ".." at the top (to go up), up to 60 subfolders (visible first, then hidden, A–Z), and "Home" at the bottom. Pick a row to `cd` into it immediately. Press ⏎ to go, Esc to close.

**Git chip.** Appears only when your folder is in a git repository. Shows the branch name. Click it (or press ⌘⇧B) to switch branches. The list shows open pull requests above the branches, each with a merge button (click once, then "confirm merge" within 3 seconds to merge). The current branch is marked "current". Merging needs `gh` installed and logged in. You can turn off pull requests in Settings › General › "Show pull requests on the branch chip".

The chip also shows `· #N` when your branch has an open pull request.

**Dirty chip.** Shows `± N` (the number of changed files). It appears only when N is above 0. Not clickable.

**Model chip.** Shows the model and, once there is a thread, a bar and percentage for how full its context is. Left-click opens the assistant menu: Model…, context, Hand off, Resume. Right-click always opens the menu. See [The assistant](The-assistant) for details. Past 85% context the label gains " → /handoff", and left-click starts a handoff directly instead of opening the menu.

**Permission chip.** Appears after the model chip (hidden if Minos is on, Chat only is active, or the provider has no tools). Click to open its menu. ⇧⇥ cycles the permission mode without opening the menu. See [Permissions and approvals](Permissions-and-approvals) for details.

**Agents chip.** Click to open the agents popup. When an agent is running, press ⌫ on its row to stop it.

All chip popups use ↑↓ to move, ⏎ to run the row, and Esc to close.

## Aliases

Type `/name` at the prompt to run a bound shell command. Any extra text is appended after one space. Built-in slash commands win over a same-named alias. Manage aliases with `/alias`. They are stored in `~/.hades/aliases.conf` and re-read live when the file changes.

See also

[Command blocks](Command-blocks), [Keyboard shortcuts](Keyboard-shortcuts), [The assistant](The-assistant)
