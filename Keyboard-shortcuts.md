A quick reference for every keyboard shortcut in hades.

## Window & tabs

| Keys | Action |
|---|---|
| ⌘T | New tab |
| ⌘K | Clear the terminal (screen, scrollback and blocks; the assistant thread is kept) |
| ⌘⇧] | Next tab |
| ⌘⇧[ | Previous tab |
| ⌘1 to ⌘9 | Go to tab 1 through 9 |
| ⌘⇧W | Close tab |
| ⌘, | Settings |
| ⌘Q | Quit |
| ⌘H | Hide hades |
| ⌘⌥H | Hide other apps |
| ⌘M | Minimize |
| ⌃⌘F | Toggle full screen |

## Panes

| Keys | Action |
|---|---|
| ⌘D | Split side by side (new pane on the right) |
| ⌘⇧D | Split stacked (new pane below) |
| ⌘W | Close the focused pane |
| ⌘⌥← | Focus the pane to the left |
| ⌘⌥→ | Focus the pane to the right |
| ⌘⌥↑ | Focus the pane above |
| ⌘⌥↓ | Focus the pane below |
| ⌘⇧R | Rename the focused pane |
| ⌘⇧M | Move the focused pane (needs at least 2 panes) |

## The input row (prompt editing)

| Keys | Action |
|---|---|
| ⏎ | Submit the line |
| ⇧⏎ or ⌥⏎ | Insert a new line (multi-line input) |
| ⌘⌫ | Clear the entire line |
| ⌘A | Select the whole line |
| ⌘X | Cut the selection |
| ⌘C | Copy the selection (or terminal selection if nothing in the row is selected) |
| ⌘V | Paste at the caret |
| ⌘Z | Undo the last "use" replacement |
| ⌘⇧K | Send typed text to the assistant, or start a new thread if empty |
| Tab | Accept a suggestion, or use a re-route row |
| ⇧⇥ | Cycle the permission mode |
| ← → | Move the caret left or right |
| ⌘← / ⌘→ | Jump to line start or end |
| Home / End | Jump to line start or end |
| ⌥← / ⌥→ | Move by word |
| ⌥⌫ / ⌥⌦ | Delete the word before or after the caret |
| ↑ / ↓ | Step through history (or move the caret in multi-line text) |
| ⇧← / ⇧→ / ⇧Home / ⇧End | Extend the selection |
| Esc | Stop an assistant reply, send a queued message the assistant is stuck on, dismiss suggestions, drop selection, or clear attachments |
| 1, 2, 3, ←, →, ⏎, Esc | Answer a permission prompt or plan card (only while row is empty) |

## Chip shortcuts

| Keys | Action |
|---|---|
| ⌘⇧P | Open or close the folder chip list |
| ⌘⇧B | Open or close the git chip list |

## Popups & menus

| Where | Keys |
|---|---|
| Suggestion popup | ↑ ↓ to move (wraps), Tab or → at end to accept, Esc to dismiss |
| Chip lists (folder, git, assistant) | ↑ ↓ to move (wraps), ⏎ to run, Esc to close |
| Permission prompt or plan card | Number or arrow key to select, ⏎ to confirm, Esc to cancel |
| Block menu | ↑ ↓ to move, ⏎ to run, Esc to close |
| Settings window | ⌘W to close |

## Find

| Keys | Action |
|---|---|
| ⌘F | Open or close the find bar |
| ⏎ | Jump to the next match |
| ⇧⏎ | Jump to the previous match |
| ⌥⌘C | Toggle case-sensitive matching |
| ⌥⌘W | Toggle whole-word matching |
| ⌥⌘R | Toggle regex matching |
| ⌘V | Paste clipboard into the find field |
| Esc | Close the find bar |

## Clipboard & editing

| Keys | Action |
|---|---|
| ⌘X | Cut selection |
| ⌘C | Copy selection |
| ⌘V | Paste at the caret or into a program |
| ⌘A | Select the whole line in the input row |

## Editor window

The Editor has additional shortcuts for editing files. See [The editor window](The-editor-window) for the complete list.

| Keys | Action |
|---|---|
| ⌘S | Save the current file |
| ⌘N | New untitled file |
| ⌘⇧V | Toggle preview |
| ⌘Z | Undo |
| ⌘⇧Z | Redo |

## A note on key routing

While a command is running or a full-screen program owns the pane, your keys go to it and hades keeps only ⌘ chords for itself. At an idle prompt, Ctrl-chords and other ⌘ or ⌥ chords that the input row doesn't use pass to the shell. This means Ctrl-C, Ctrl-R, and other shell shortcuts work as expected. ⌘C never sends Ctrl-C.

See also

[The input row](The-input-row), [Panes and tabs](Panes-and-tabs), [Command blocks](Command-blocks)
