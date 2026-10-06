## Requirements

Hades requires macOS 26 or newer.

## Installing from the DMG

1. Download `Hades-<version>.dmg` from the [Materia-Works/hades-releases](https://github.com/Materia-Works/hades-releases/releases) page.
2. Open the DMG file.
3. Drag the Hades app into the Applications folder.
4. Run Hades from Applications.

## First launch

When you open Hades for the first time, a notification permission dialog appears. Click "Allow" so you receive notifications when commands finish or the assistant needs your answer. You can turn notifications on or off later in Settings.

The Cerberus autocomplete model is not part of the app. It is about 0.9 GB and is downloaded only after you click "Download model" in Settings › Autocomplete and confirm.

## Checking for updates

Type `/update` at the prompt, or use the Hades menu and choose "Check for Updates…". A note appears showing the result:

- "hades X.Y.Z is up to date" — you are running the latest version.
- "hades X.Y.Z available" — a newer version is ready. Click the **install** pill.
- "update check failed: …" — the check did not complete. Run `/update` again to retry.

Hades also checks once by itself when it starts (Settings › General › "Check for updates at launch", on by default). That check stays quiet unless a newer version exists; then the "hades X.Y.Z available" note with its **install** pill appears in the focused pane.

## What happens during an update

1. Hades downloads the new version and verifies its signature against a key built into the app.
2. Nothing is written to disk until the signature passes, and the saved file is compared with the verified bytes again before install.
3. The code signing identity is checked: the new app must carry the same Developer ID and Team ID as the running app, or the swap is refused before the old app is touched.
4. If a step fails, you see "update failed: <reason>". If the swap itself fails, the old app is restored.
5. If everything passes, you see "hades X.Y.Z installed" with a **relaunch** pill.
6. Click **relaunch** to quit and restart with the new version.
7. The old app is moved aside, never deleted outright. After a successful relaunch it is cleaned up.

If the Editor has unsaved files, a sheet asks "Quit without saving?" with details about which files will be lost. Choose "Quit Without Saving" to proceed, or "Cancel" to save first.

See also: [Settings](Settings), [Troubleshooting](Troubleshooting)
