Each pane has its own thread — one conversation history per pane. A thread carries the pane's provider settings and its context usage. Threads survive a restart and can be resumed later.

## One thread per pane

Each pane has its own thread, and every finished turn is saved. If you move to another pane and talk to the assistant there, it is a different thread with its own history and settings.

The thread's own provider, model and effort settings win for that pane, even if you change Settings later.

## The assistant chip

The assistant chip sits on the prompt's chip line, showing the model name or provider name. When the pane has a thread, it also shows context usage: `sonnet-5 ▮▮▯▯▯ 42% · 84k`.

The bar is five cells. It turns yellow above 70% usage and red above 85%. Past 85%, the label gains " → /handoff". Then a left click on the chip starts a handoff directly.

Click the chip (or right-click it at any time) to open the menu:

- **"Model…"** — pick a model for this pane.
- **"Context usage"** — see the `/context` block.
- **"Hand off"** — start a fresh session seeded with this one.
- **"Resume a thread…"** — continue a saved thread of this project.

"Context usage" and "Hand off" are greyed until the pane has a thread.

## Checking context usage: /context

Type `/context` to see a card showing how full this pane's thread is:

- The header names the provider, model, and total size (e.g. `context · claude · sonnet-5 · 84k / 200k`).
- Four ten-cell bars show the split: "system + tools", "terminal sight" (with a read count), "transcript" (with a turn count), and "free".
- On a fresh thread it says "new thread · nothing sent yet".
- If the window size is unknown, only tokens are shown.

## Handoff: starting a fresh session

When a thread gets full or you want to reset context, you run a handoff. The assistant writes a fixed-format summary, hades saves it, and the next message starts a fresh session seeded with that summary.

**`/handoff [focus]`** — run a handoff now.

- Bare `/handoff` asks the assistant to write a summary of the current state.
- `/handoff <focus>` tells the summary to keep `<focus>` in mind for the next session.
- A success note reads: "handoff · session N of this thread … written to …"

**`/compact`** — alias of `/handoff`.

### Handoff file location

The handoff is saved to `~/.hades/handoffs/<timestamp>.md` when you are not in a git repository. When the pane is in a git repository, it goes to `<repo>/.hades/handoffs/` instead.

### When handoff does not run

- **While an agent is running:** "handoff · not now … an agent is still running in this thread; hand off once it finishes". Automatic handoff waits.
- **With no thread yet:** "handoff · nothing to hand off".
- **If the reply format is wrong:** "handoff · not taken … the session is kept".
- **Typed while a turn runs:** `/handoff` queues behind the turn.

## Automatic handoff

Once a thread reaches 85% of a known context window, an automatic handoff fires at the end of the turn. The note reads "handoff · automatic at 85%".

## New thread: /new and ⌘⇧K

### /new

Type `/new` to save the current thread and start a fresh one on this pane.

- A running turn is cancelled first.
- The note reads: "new · fresh session — /resume brings the old one back"
- You can resume the old thread later with `/resume`.

### ⌘⇧K on an empty prompt

Pressing ⌘⇧K with nothing typed also starts a new thread — same as `/new`.

If the last turn carries a "◬ this thread began in <folder>…" notice, ⌘⇧K instead runs the "⌘⇧K new thread here" action embedded in that notice.

### ⌘K (clear terminal)

⌘K clears the terminal pane (screen, scrollback, and command blocks). The assistant thread is kept. Replies are hidden from view but the thread survives.

## Renaming a thread: /rename

Type `/rename [title]` to set a custom name for this thread.

- Bare `/rename` prints the current title or "(untitled)".
- `/rename New Title` saves the title.
- Refused while a turn runs: "rename · not now".

The title is shown in the `/resume` picker and helps you find threads later.

## Resuming a saved thread: /resume

Type `/resume` to open a picker of this project's saved threads, newest first.

Each row shows:
- The thread title
- Provider, model, turn count, and age (e.g. "claude · sonnet-5 · 12 turns · 5 min ago")
- The sub-folder if it is different from the current one

Press ⏎ to resume or esc to close. The footer shows the count.

**Variants:**

- `/resume all` groups by project instead of the current project only.
- `/resume <n>` resumes row n (1-based) without opening the picker.

A resumed thread restores its provider, model, effort and permission mode, with a note like "<title> · 12 turns · 5 min ago · the next message continues it". The thread opens with a line "↳ resumed · N turns · <age>" and an "open transcript" pill that opens a preview of the old conversation in the Editor window. If the provider's session file is gone, the line shows without the pill.

### Errors

- "resume · nothing to resume"
- "resume · no directory yet"
- "resume · not found"
- "resume · not now" — while a turn is running.

### Resume in the chip menu

Click the assistant chip and select "Resume a thread…" to open the same picker.

## Threads surviving a restart

When you quit hades and reopen it, each pane's thread is restored to the same pane. The pane remembers its thread id in the workspace file.

If a thread's transcript is missing when you restart, the pane shows "resume · transcript gone … the provider's transcript for this thread is gone; starting fresh".

## Where threads are saved

Finished turns are saved to `threads.json` next to `hades.json` in `~/.hades/`. Threads are filed per project — the folder holding `.git`, or the current folder otherwise. Each project keeps the newest 50.

The thread record holds the id, provider, session ids, model, effort, permission mode, turn count, context counters, the title (first 60 characters), allowed-for-session grants, and timestamps. It does not hold the reply text — only the metadata to resume.

A backup is kept once as `threads.json.bak-refile` if a repair moves threads.

See also: [The assistant](The-assistant), [Permissions and approvals](Permissions-and-approvals), [Slash commands](Slash-commands)
