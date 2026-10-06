## The assistant says "not signed in"

The assistant needs you to be signed in. Settings shows the state in the provider's status line.

- **Claude Code:** the status reads "claude <version> · not signed in". Sign in to Claude with the `claude` tool.
- **Codex:** the status reads "codex <version> · not logged in (run: codex login)". Run `codex login` in a terminal.

## "claude not found on PATH" or "codex not found on PATH"

The `claude` or `codex` command-line tool is not installed or not on your PATH. Hades looks on your PATH, then in `~/.local/bin`, `/opt/homebrew/bin`, `/usr/local/bin` and `/usr/bin`.

## "server not reachable" (Local provider)

The Local assistant provider cannot connect to your model server.

- Check that your model server is running on the URL in Settings > Assistant > Local Server.
- Check that the URL is `http://localhost:1234/v1` or another loopback or Tailscale address. A hostname other than `localhost` is refused, as is any non-Tailscale IP.

## "Minos is disabled in Settings"

To use `/minos`, turn on Minos mode in Settings > Assistant tab, Plan mode section, toggle "Minos mode". Then run `/minos` again.

## Notifications not appearing

Check two places:

1. **In Hades Settings:** Settings > Notifications. Make sure "Notifications" is toggled on.
2. **In System Settings:** System Settings > Notifications. Make sure notifications are allowed for Hades. If macOS denied permission, the Notifications row in Hades shows an "Open System Settings" link.

Also note that command and reply notifications only fire when they took at least "Notify after" seconds, and nothing is shown while you are looking at the pane in the front window.

## Cerberus model not downloaded

The Cerberus autocomplete model must be downloaded before it can make suggestions.

1. Go to Settings > Autocomplete tab.
2. Make sure "Cerberus" is selected as your autocomplete provider.
3. Look at the Status row. If it says "Model not downloaded", click the **Download model** button.
4. Wait for the download to complete. It is about 0.9 GB.

If the download fails, the status reads "Download failed: <reason>" and a **Retry** button appears.

## Update check failed

If the check fails, the note reads "update check failed: <reason>". Run `/update` again to retry. The reason may mention the "model release feed" even though this is an app update check.

## View jumped to the bottom

If you scroll up to read old output, the view jumps back to the bottom when you type or press ⏎.

## Copying the wrong text

When you select and copy text:
- **Part of an assistant reply line:** exactly the highlighted characters are copied.
- **A whole assistant reply line:** its raw Markdown is copied.

Use ⌘C to copy, or enable "Copy on selection" in Settings > General to auto-copy when you release the mouse.

## A line went to the wrong place

If Hades sent a line to the assistant when you meant the shell, a row appears: "⚚ read as a question   ⇥ run as command". Press ⇥ on the empty prompt, or click the chip, to run it in the shell instead. If a shell command exits with "command not found", the row reads "✦ command not found   ⇥ ask the assistant instead"; ⇥ or a click sends that line to the assistant.

See also: [The input row](The-input-row), [Settings](Settings), [Your data and privacy](Your-data-and-privacy)
