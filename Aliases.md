Aliases are your own `/name` shortcuts for shell commands.

## What aliases do

Type `/myalias` or `/myalias extra words` and Hades types your defined command plus the extra words into the pane, as if you typed it yourself. It runs in the same folder with the same environment and history. It does not appear as a special block; it looks like you typed the command.

## Creating and managing aliases

Type `/alias` to list all your aliases. Each line reads `  /name  —  command`.

**`/alias <name>`** shows the command for that alias, or "/<name> is not defined".

**`/alias <name> <command…>`** saves a new alias or overwrites an existing one. The reply is "alias /<name> → <command>". A bad name gives "invalid alias name: '<name>' (must be a bareword, no spaces or '/')".

**`/alias -r <name>`** removes it. The reply is "removed /<name>", or "/<name> is not defined". Bare `/alias -r` alone gives "usage: /alias -r <name>".

Registering or updating an alias rewrites the file, keeping comments and other lines in place. The write is atomic, and the new alias works immediately.

## The aliases file

Aliases live in **`~/.hades/aliases.conf`**, a plain text file. Format:

```
# This is a comment
name = command
another = some other command
```

- Lines starting with `#` are comments.
- Blank lines are ignored.
- Each line is `name = command`.
- Duplicate names resolve to the last one (last one wins).
- The file is live-reloaded. Edit it by hand and changes appear in about 250 ms while Hades runs.

Hades creates the file if it doesn't exist when you first click "Reveal" in Settings > Commands.

**Bad lines:** If a line is bad, the last good set is kept and a notice names the bad line.

## Reserved names

You cannot alias these built-in commands:

- `/help`
- `/alias`
- `/update`
- `/edit`

If you try, the message is "/<name> is a builtin command — cannot alias a builtin (builtins win)".

## Viewing the file

In Settings > Commands, under "Command aliases", click "Reveal" to show the file in Finder.

See also: [[Settings|Settings]], [[Background-tasks|Background-tasks]], [[Assistant|The-assistant]]
