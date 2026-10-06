## Files stored on your Mac

Most Hades data lives under `~/.hades/`. Here is what is stored there:

| File | What it holds |
|---|---|
| `hades.json` | Every Settings value you change. No API key. |
| `history.jsonl` | Every line you submit at the prompt: shell lines, slash lines and questions to the assistant. |
| `threads.json` | List of saved assistant threads: titles, models, context size, timestamps. Not the reply text. Keeps the 50 newest per project. |
| `workspace.json` | Open tabs, pane layout, each pane's folder, thread pointers. |
| `corrections.jsonl` | Each time you use a hatch to re-route a line: the time, the kind of hatch and the line you typed (only while "Keep a local corrections log" is on). Never sent anywhere. |
| `aliases.conf` | Your `/name` command aliases. |
| `notify-endpoint.json` | Internal port and token for local notifications. |
| `handoffs/` | Handoff summaries you create with `/handoff`. |
| `minos/` | Minos project records (plans, reviews, deliveries). |
| `images/` | Verified generated images. |
| `cerberus/` | The downloaded Cerberus autocomplete model. |
| `app-update/staging/` | In-flight app update files (cleaned up after install). |

### In git repositories

When you use the assistant or Minos mode in a git repository, two folders are written to the repo root:

- `.hades/minos/` — Minos project records (plans, reviews, results).
- `.hades/handoffs/` — Handoff files from `/handoff`.

That is why `.hades/` shows up as untracked in repositories.

### Diagnostic logging

Only when you turn on "Diagnostic logging" in Settings > General, Hades writes performance traces to `~/Library/Logs/Hades/diagnostics.log`. You can also turn it on with `/debug`.

### Attachment cache

When you click an attachment in the assistant's reply and it opens in Preview, it is written to `~/Library/Caches/hades/attachments/`.

### Keychain

The optional Local API key (for a local model server) is stored in the macOS Keychain, never in the `hades.json` settings file.

## Opt-in output capture

You can turn on raw terminal capture for debugging. This is OFF by default.

To enable it, create an empty file:
```
~/.hades/pty-capture
```

The next time you open a pane, its output is captured byte-for-byte to `$TMPDIR/hades-pty-capture/`. Two files are written per pane: a `.bin` file with raw bytes and an `.idx` file with timing. These files **can include secrets** (passwords, API keys, etc.), so delete them when you are done troubleshooting. Hades never cleans that folder.

To turn it off, delete the flag file `~/.hades/pty-capture`.

## What leaves your Mac and when

What leaves your Mac, and when:

### Update checks

When you type `/update`, choose Hades › "Check for Updates…", or open the Settings window, Hades checks GitHub's API for new releases. This sends:
- An HTTPS request to api.github.com
- Your computer's IP address and a user-agent string
- Nothing else that Hades adds

Download of the update only happens after you click **install**.

### Cerberus model

The autocomplete model is downloaded from GitHub releases on demand (about 0.9 GB). This also sends your IP address to GitHub.

### Pull requests

If you turn on "Show pull requests on the branch chip" in Settings, Hades runs your installed `gh` CLI to fetch pull requests. The `gh` command uses your GitHub login to contact GitHub.

### Claude Code / Codex / Local

**Claude Code:** Hades runs your `claude` CLI. Everything it sends is controlled by your Claude Code account and configuration. Hades does not intercept or proxy it. Same for **Codex**: Hades runs your `codex` CLI using your Codex login.

**Local model:** Requests go to the server URL you configure (default `http://localhost:1234/v1`). Hades only allows loopback (`localhost`) or Tailscale addresses for security. If Local is your autocomplete provider, the partial command line you are typing is sent to that server as you type, along with the API key if you set one.

**Apple FM:** Apple's on-device model, served locally by `fm serve`. Conversation only.

### Prompt context

When "Enable Hades sight" is on (default), Hades automatically includes context with every question:
- The last finished shell command (with output up to 80 lines)
- For Claude and Codex, tools to read panes, the screen and your selection

This context is pasted into the prompt for any provider. Secrets in the terminal-reading **tools** (Claude/Codex only) are masked, but secrets in the **automatic paste** of the last command are not masked. To avoid this, turn "Enable Hades sight" off in Settings > Assistant.

### On-device options

- **Cerberus:** On-device, no network. It runs as a local service on your Mac.
- **Apple FM:** Apple's on-device model. Runs locally, no network.

## Plain sight and last command

With "Enable Hades sight" on, the last finished command is pasted into every question you ask the assistant: the command, its exit code and its last 80 lines of output (capped at 8,000 characters). This goes to whichever provider you use, and secrets in that paste are not masked. Masking applies only to what the assistant reads through its own terminal-reading tools. A command you abandoned with ^C or an empty Enter is not included.

"Ask about this" on a command block attaches that block's command, exit code and output to your question whatever the sight setting says.

To stop all of this, turn "Enable Hades sight" off in Settings. Turning "Enable assistant" off stops the assistant's access to your terminal output altogether.

See also: [Settings](Settings), [Notifications](Notifications)
