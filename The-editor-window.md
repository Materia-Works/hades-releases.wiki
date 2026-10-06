The Editor is one borderless window separate from the terminal, with all your files as tabs inside it.

## What it is and when it opens

Open files stay as tabs in the Editor window. Opening a file that's already open just switches to its tab, so you always have one tab per file.

The window can collapse. Close the last tab, or click the chevron-down button in the tab bar, and the window shrinks away—but your open tabs and unsaved edits are kept. A button appears in the terminal window's title bar to bring the Editor back.

## How to open files

- **Type `/edit <path>`** in the input row. `~` and `~/…` expand to your home folder. A relative path is resolved against the shell pane's current folder, falling back to your home folder. If the file doesn't exist, an empty new-file buffer opens, and ⌘S saves it at that path.
  - Bare `/edit` opens an empty buffer with no path.
  - Directories, files over 10 MiB, files that are not valid UTF-8 text, and unreadable files show "hades: cannot open <path>: <reason>".

- **⌘-click a file path or link** in the terminal output, or right-click and choose "Open". If the Editor can't open it (binary or unreadable), it falls back to your system's default app.

- **From assistant cards:**
  - Diff cards have an "open" pill.
  - [Minos delivered](Minos-mode) cards: ⌘-click a file row to open it.

- **From transcripts:**
  - A resumed thread's "open transcript" pill and an agent line's "open in editor" pill open the transcript as a read-only tab.

- **Finder "Open With" and drag-and-drop:**
  - Hades is offered under "Open With" for text, source code, JSON, Markdown, shell scripts, and most other files.
  - Files open in the Editor window. Dropped folders open a new terminal tab in that folder.

- **Global shortcut:** Open Settings > General and set "Show Editor from any app" (default ⇧⌥⌘N). Press it from any app to show the Editor. If the Editor is collapsed or Hades is in the background, it shows the Editor (an empty Editor opens an Untitled tab). If the Editor is shown and focused, it collapses it. If the Editor is shown but not focused, it brings it to the front.

## Tabs and new files

- **Tab label** is the file name. Pathless files read "Untitled", "Untitled 2", etc., in italic until you save them.
- **Yellow dot** on a tab means unsaved changes.
- **Click a tab** to switch, or press ⌘⇧] / ⌘⇧[ for the next / previous tab (it wraps around). When tabs overflow, a "+N more files" pill collapses them into a dropdown list.
- **⌘N** makes a new Untitled tab (requires the Editor window to be frontmost).

## Saving and closing

**⌘S** (or Edit > "Save File") saves the active tab. For an Untitled tab, a Save panel opens with the starting folder as the focused pane's folder (or your home folder). The name field starts with "Untitled" with no extension. OK gives the tab that path; Cancel leaves it as Untitled.

**Save on quit:** If any Editor tabs have unsaved changes and you quit Hades or relaunch after an update, a sheet asks "Quit without saving?" with buttons "Cancel" and "Quit Without Saving".

**Close a tab:** click the × on its pill, or press ⌘W or ⌘⇧W for the active tab. If the tab has unsaved changes, a macOS alert asks to save, discard, or cancel.

If a file changes on disk while you edit, a notice reads "changed on disk · ⌘S overwrites". ⌘S replaces the file with your edits. Tabs with no unsaved changes silently reload when the file changes on disk.

**Closing the last tab** collapses the Editor window (your tabs and edits are kept).

Read-only tabs (transcripts) cannot be edited or saved; ⌘S on one shows "read-only · not saved" under the file.

If a save cannot write the file (a folder that is gone, no permission), a line under the file reads "not saved: <reason>" and the yellow dot stays. It clears on your next edit or a good save.

## Editing, formatting, and keys

Inside the Editor:

- **Standard keys:** ⌘A, ⌘C, ⌘X, ⌘V, ⌘Z, ⇧⌘Z. Line start/end: ⌘← / ⌘→. Document start/end: ⌘↑ / ⌘↓. Extend selection with ⇧.
- **Word and character deletion:** ⌥← / ⌥→ move by word. ⌫ deletes backward, ⌦ deletes forward. ⌥ deletes by word.
- **Selection:** Arrow keys, Home, End, PageUp, PageDown. Double-click selects a word, triple-click selects a line, drag selects. Esc drops the selection. (Selecting text in the editor does not auto-copy, unlike the terminal.)
- **Comments:** ⌘/ toggles comments for the language.
- **Enter and Tab** work in the editor, and text soft-wraps to the window width.

**⇧⌥F** formats the file with the language's formatter (if installed on your PATH):

- Rust: `rustfmt`
- Go: `gofmt`
- Python: `ruff format`, else `black`
- JavaScript / TypeScript / JSON / CSS / HTML / Markdown / YAML: `prettier`
- Shell: `shfmt`
- TOML: `taplo`
- JSON has a built-in formatter as fallback.

The formatter also searches in `/opt/homebrew/bin`, `/usr/local/bin`, `~/.cargo/bin`, `~/go/bin`, `~/.local/bin`, and `~/.bun/bin`. The format replaces the whole buffer in one undo step and needs the file to have a path. It times out after 10 seconds.

Syntax highlighting is automatic for many languages.

## Find and replace

**⌘F** (or Edit > "Find…") opens the find bar and closes it when pressed again. It does nothing while a preview is showing.

**⌥⌘F** opens the bar with the Replace field focused.

In the bar:

- A "Find" and a "Replace" field.
- Mode pills: "Aa" (case sensitive), "ab" (whole word), ".*" (regular expression). Keys: ⌥⌘C, ⌥⌘W, ⌥⌘R toggle them.
- Buttons "Replace" (one match) and "All" (one undo step).
- Up and down arrow buttons to jump between matches.
- Footer: "N match(es)" and hints "⏎ next · ⇧⏎ previous · ⌥⏎ all · esc close".

**Keys in the bar:**

- Enter in Find: next match. ⇧Enter: previous.
- Enter in Replace: replace the current match. ⌥Enter: replace all.
- Tab switches between Find and Replace fields.
- Esc closes the bar.
- ⌘V pastes into the focused field (as one line).

## Preview mode

**⌘⇧V** toggles preview. A SOURCE / PREVIEW segment in the footer does the same by click.

Preview works for:

- **Markdown** (.md, .markdown): renders the document with Mermaid diagrams. Text is selectable and copyable.
- **JSON** (.json, .jsonc, .json5): tree view with disclosure triangles. Root and its children are open by default.
- **Transcripts** (.jsonl inside `~/.claude/projects/…` or `~/.codex/sessions/…` folders): same format as the assistant pane, scrolled to the end, read-only. Long tool commands end in "…".

The preview shows the buffer as you edit it, not the file on disk, and never changes it. The preview resets when you close the tab.

## Read-only transcripts

Transcripts opened from transcript pills and agent lines show a "READ-ONLY" pill in the footer. You cannot edit or save them. They open with the preview already on.

## Scrollbar

A thin overlay scrollbar appears while you scroll (wheel, thumb drag, or keyboard moves) and hides 1 second after the last scroll. The thumb can be dragged in source view and in the Markdown, JSON and transcript previews.

See also: [Assistant](The-assistant), [Minos mode](Minos-mode), [Background-tasks](Background-tasks)
