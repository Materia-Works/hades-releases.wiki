![Background tasks and agents](images/feature-background.png)

Run shell commands in the background and let other work continue in the same pane.

## Starting a background task

Type **`/bg <command>`** in the input row. The command runs in your default shell (Settings › General › "Default shell") in the pane's current folder, so your PATH and aliases apply.

### Other ways to start one

- **From a command block:** Open the block menu (click `hades` in the block's header) and choose "Run in background". The same line runs in a hidden terminal and shows up as a line. It is greyed out while the block is still running.
- **From an assistant reply:** When the assistant proposes a shell command, press Tab (or click the proposed command) to run it as a background task.

Any number of tasks can run at once in the same pane. They all die when you close the pane or quit Hades. Nothing persists.

## Listing tasks

Type **`/bg`** alone to list the pane's tasks. Each line shows:

```
<n>  <status>  <elapsed>  <command>
```

Status is "running", "done", "failed (<code>)", "failed", or "cancelled". An empty list reads "no background tasks in this pane — /bg <cmd> starts one".

## Cancelling a task

Type **`/bg cancel <n>`** to kill task n and its shell.

A bare `/bg cancel` or `/bg cancel <non-number>` falls back to the list.

## The task line

A task appears as a line reading:

```
● background · <command, 48 chars> · <elapsed> · <last output line, 60 chars>
```

The "●" on the left opens a menu with:

- **peek** / **hide** — unfold or fold the last 12 lines of output under the line. "(no output yet)" if nothing has printed. The task keeps the last 200 lines.
- **open in a pane** — open the task's output as a read-only split pane titled "task N · <command>". The output updates live as the task runs. ⌘W closes that pane.
- **Copy output** — copy the task's output.
- **Cancel** (while running) or **Rerun** (after it finishes) — kill the job and its shell, or run the same line again as a new task.
- **Collapse** / **Expand**.
- **Ask why** (only if the task failed) — "the exit code and the tail, in context" goes to the assistant with the lead "This background task failed. Explain why, and propose the command that fixes it."

Footer in the menu: "⏎ pick · ↑↓ move · esc close".

## When a task fails

If a task finishes with a non-zero exit code, the line shows **"✦ it failed"** with a **"⇥ ask why"** chip beside it. With the assistant on, Tab or a click on the chip sends the exit code and output tail to the assistant.

See also: [Minos mode](Minos-mode), [Assistant](The-assistant), [Settings](Settings)
