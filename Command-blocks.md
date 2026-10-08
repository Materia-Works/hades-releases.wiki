![Every command is a block](images/feature-blocks.png)

Every command you run gets a header line showing the command you typed, its exit status, and controls to interact with the output.

## The header and exit badge

The header reads `hades ❯ <your command>`. "hades" is bright red, the chevron is dim, and the command text is bold.

To the right sits an exit badge:
- `[0]` in green means success (exit code 0).
- `[N]` in red means the command failed with exit code N.
- `[?]` in red means the command was cut off (interrupted by the next prompt).
- A running command has no badge yet.
- An abandoned prompt (you pressed ⏎ on nothing, or sent Ctrl-C) shows only the bare `hades ❯` with no command.

## Folding long output

A block with 10 or more output rows shows a fold control. Click the `❯` chevron in the header to fold or unfold the block. A folded block shows ` > — N lines` after the command, where N is the line count.

The block menu's "Collapse" / "Expand" row does the same thing.

Fold state is kept per pane while hades is running.

## The block menu

Click the word `hades` in a header, or click the `❯` chevron of a block with fewer than 10 rows. (On long blocks, the `❯` folds instead of opening the menu.) There is no right-click block menu; right-click gives the pane menu.

The menu has two groups:

**Assistant group** (when the assistant is on):
- Explain this output
- Fix it
- Ask about this

**Block group:**
- Copy output (copies trimmed: trailing spaces and blank rows removed)
- Copy command
- Rerun (runs the same line again)
- Run in background (runs the line again in a hidden terminal, showing it as a line in the output)
- Collapse or Expand (depending on the block's current state)

While the command is still running, Rerun, Run in background, and the three assistant items are greyed. With the assistant off in Settings, the three assistant items are greyed.

The footer says "⏎ run · ↑↓ move · esc close", with "block N" on the right.

Special actions:
- "Explain" and "Fix it" send a ready-made prompt plus the command, exit code, and output tail to the assistant.
- "Ask about this" fills the input row with `` About `<command>`: `` and sends the block along with your question.

## Clearing the terminal

Press ⌘K, type `clear` or `reset` at the prompt (or use the menu Shell › "Clear Terminal" or right-click "Clear") to clear the screen, scrollback, and block list in one go. The assistant thread is kept—any replies on screen stop painting but the conversation is not lost. A `clear` with arguments, or inside a longer line, still goes to the shell; `command reset` runs the shell's real `reset` (which also repairs a garbled terminal).

## Scrolling and following

Use the mouse wheel or trackpad to scroll. A draggable scrollbar thumb appears.

When you submit a line or start typing, the view jumps to the bottom and follows new output.

## Full-screen programs

When you run a program that uses the full screen (like vim, less, or a TUI), hades detects it and gets out of the way:

- Your keys go straight to the program: arrows, Esc, Ctrl-chords, and function keys all pass through. hades only keeps ⌘-chords for itself.
- The input row and chips are hidden.
- Pasting goes straight to the program.
- A file dropped on the pane is pasted as a path.
- The right-click menu does not open while the program is tracking the mouse. Hold Shift to select text anyway (shift-click or shift-drag).

See also

[The input row](The-input-row), [Panes and tabs](Panes-and-tabs), [Keyboard shortcuts](Keyboard-shortcuts)
