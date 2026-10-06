Find text in a pane, select and copy output, paste from the clipboard, and drag files into hades.

## Finding text

Press ⌘F in a pane to open the find bar (floating at the top-right). A second ⌘F closes it.

The bar has a text field, a counter ("3 / 12" means 3 of 12 matches), and three toggles:
- "Aa" for case-sensitive matching
- "ab" for whole-word only
- ".*" for regex (invalid regex shows a red border)

Then up and down arrow buttons and a close button.

The footer says "⏎ next · ⇧⏎ previous · esc close", plus the match count on the right.

**Keys while the find bar is open:**
- ⏎ jumps to the next match.
- ⇧⏎ jumps to the previous match (both wrap around).
- Esc closes the bar.
- ⌥⌘C, ⌥⌘W, ⌥⌘R flip the case, whole-word, and regex toggles.
- ⌘V pastes the clipboard into the find field (line breaks become spaces).
- Other ⌘-chords pass through.

While the find bar is open, ⌘C/⌘V/⌘X/⌘A are not sent to the terminal.

Matches are highlighted in the pane.

## Selecting and copying

Click-drag to select text. Double-click to select a word. Triple-click to select the whole line. Hold Shift and click to extend a selection. With a mouse-tracking program, hold Shift to select even while the program is using the mouse.

"Copy on selection" is off by default. Turn it on in Settings › General to auto-copy when you release the mouse (or finish a double/triple-click). This also applies to selections in the input row.

Press ⌘C to copy the selection, or use the right-click menu "Copy" option.

Selecting in the input row drops the terminal selection, and vice versa. Only one selection exists per pane.

When you select part of an assistant reply, copying gets exactly the highlighted characters. A whole line copies its raw Markdown source.

## Pasting

Press ⌘V at an idle prompt to insert the text at the caret in the input row. Nothing runs until you press ⏎.

If an image is on the clipboard and the assistant is on, it becomes an attachment card named `pasted-N.ext`. Hades accepts PNG, JPEG, GIF, and WebP. Other image formats paste as text.

If you copied files in Finder, or the pasted text is only file paths (one per line, quoted or `file://` URLs allowed), then every attachable file becomes a card and the rest are inserted as paths. If no file is attachable, the text pastes normally.

**Pasting into a running program:** A confirmation bar appears at the top-left: "Paste N lines?" with "Paste" and "Cancel" buttons. ⏎ confirms, Esc cancels. This applies only when the program has not asked for bracketed paste.

**Attachment files:** hades accepts PNG, JPEG, GIF, WebP (up to 5 MB each), PDF (up to 32 MB), and plain text files like .txt, .md, .csv, .log, .json (up to 1 MB each). Up to 10 files, total 7 MB. Attachments need Claude or Codex; other providers show "attachments need Claude or Codex".

The attachment cards appear as a strip above the prompt. Each card has an × to remove it and can be clicked to open the file.

## Drag and drop

Drag files onto a pane. While you drag (the pane has the assistant on and is idle), an outline appears with the cue "drop to attach · ⌥ for the path".

Holding ⌥ while you drop puts the file path in the input row instead of attaching it.

Dragging off the window or cancelling clears the outline. If a program is running in the pane, dropping a file pastes its escaped path into the program instead.

**Dragged files become:**
- Attachment cards for PNG, JPEG, GIF, WebP, PDF, and plain text files (.txt, .md, .csv, .log, .json).
- A quoted path followed by a space for everything else. Dropping on the pane body appends it to the end of the line; dropping on the input row inserts it at the caret.

Paths with only letters, digits, and `. _ - / @ + : , =` are left bare. Anything else (including spaces) gets wrapped in single quotes.

## Links

URLs and file paths are interactive.

**⌘-click on a link:**
- A URL opens in your default browser.
- A file path opens in its default app. Folders open in Finder.
- A trailing `:line:col` on a path is ignored.
- `~` expands to your home folder.
- Relative paths use the pane's current folder.
- If the path doesn't exist, nothing happens.

**Plain click on terminal hyperlinks:** hades recognizes OSC 8 terminal hyperlinks and opens them with a plain click (no ⌘ needed).

**Hover and appearance:**
- When you move the mouse over a link with ⌘ held, it underlines and shows a pointing-hand cursor.
- Links are also underlined at rest.

**Right-click over a link:** See the "Right-click menu" section in [[Panes and tabs|Panes-and-tabs]].

See also

[[The input row|The-input-row]], [[Panes and tabs|Panes-and-tabs]], [[Keyboard shortcuts|Keyboard-shortcuts]]
