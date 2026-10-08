![Panes, tabs and the editor window](images/feature-panes-editor.png)

hades splits the terminal into tabs and panes (within each tab), so you can work in multiple shells at once.

## Tabs

The tab strip is always visible, showing pill-shaped tabs. Each tab has a dot and a name (the name you gave it, or the first pane's name, or the terminal's own title, or just "Tab").

**New tab:** Click the "+" button after the last pill, press ⌘T, use the menu Shell › "New Tab", or right-click › "New Tab". The new tab opens in the same folder as your current pane or in the starting folder, depending on Settings › General › "New tab opens in" ("Same directory" or "Starting directory").

**Switch tabs:** Click a pill, or use ⌘1–⌘9 to jump to tab N. ⌘⇧] goes to the next tab and ⌘⇧[ to the previous (wrapping around). Switching returns you to whichever pane you were last focused on in that tab.

**Rename a tab:** Double-click a pill, type the new name, and press ⏎. Esc cancels, or click away to commit. The old name starts selected. An empty name goes back to automatic (based on the first pane or terminal title).

**Reorder tabs:** Drag a pill onto another.

**Close a tab:** The × button appears when you hover a pill, or press ⌘⇧W. Closing the last tab quits hades. You can turn on "Confirm before quit" in Settings › General to be asked first.

## Panes

Within a tab you can split the space into multiple panes, each running its own shell.

**Split:** ⌘D splits the current pane in half, side by side (new pane on the right). ⌘⇧D stacks them vertically (new pane below). Both also appear in the menu Shell › "Split Pane Right" / "Split Pane Down", and in the right-click menu. The new pane opens in the same folder and takes focus.

**Focus:** Click any pane to focus it. Or use ⌘⌥← ⌘⌥→ ⌘⌥↑ ⌘⌥↓ to move to the neighbouring pane (left, right, up, or down).

**Close:** ⌘W closes the focused pane. Focus moves to a neighbour. The last pane in a tab closes the tab, and the last tab quits.

**Resize:** Drag the divider between panes. The minimum pane size is 60 points.

**Pane titles:** When a tab has two or more panes, each pane shows a small title pill in its top-right corner. The title is the name you gave it, or the terminal's own title.

**Rename a pane:** Double-click the pane's title pill to edit it inline. Or press ⌘⇧R. Type the new name and press ⏎. Esc cancels. The name is sticky. An empty name goes back to automatic.

**Move a pane:** Right-click the pane's title pill, press ⌘⇧M, or use the right-click menu › "Move Pane to Split…". Then:
- Click the left or right half of another pane to land yours beside it (hover to preview).
- Or press Tab to cycle through targets, ← or ↑ for the first half, → or ↓ for the second half, then ⏎ to commit.
- Esc cancels.

If you're renaming a pane, ⌘⇧M is ignored.

## Right-click menu

Right-click a pane's body (not the title pill) to see:

- New Tab
- Split Right
- Split Down
- Move Pane to Split… (greyed if there's only one pane)
- Copy (greyed if nothing is selected)
- Paste (greyed if the clipboard is empty)
- Clear
- Close Pane

Over a link in the terminal output:
- On a URL: "Open Link" and "Copy Link"
- On a file path: "Open", "Reveal in Finder", "Copy Path"

The menu is the native macOS menu.

Right-clicking the pane title pill does not open this menu—it starts a pane move instead.

## Quitting

Press ⌘Q to quit hades. If "Confirm before quit" is on in Settings › General, a sheet asks "Quit Hades?" with the message "All terminal sessions and panes will be closed." and buttons "Quit" / "Cancel". If an agent is running, you get a leave panel instead.

hades keeps your tab and pane layout, plus your editor file tabs, in a workspace file. On the next launch with "Restore last session" on, your tabs and panes reopen.

See also

[The input row](The-input-row), [Keyboard shortcuts](Keyboard-shortcuts), [Find, select and paste](Find-select-and-paste)
