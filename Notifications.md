Hades notifies you when something needs attention and you are not looking at the window.

## Notification settings

All notifications are controlled by three rows in Settings > Notifications:

1. **Notifications** — Master toggle. Turn this off to disable all notifications.
2. **Terminal pane rings the bell** — Get notifications when an any interactive program beeps — vim, an editor prompt, a build beep.
3. **Notify after** — The minimum time a command or assistant reply must have taken before it notifies. Range is 3 to 120 seconds (default 10).

## When Hades notifies

Hades notifies you in these situations:

- A shell command finished and took at least the "Notify after" time.
- An assistant reply finished and took at least that time.
- The assistant is asking you a question (this ignores the "Notify after" time).
- The assistant needs a permission decision (edit, run, or tool use).
- A pane rings the bell (BEL character from an interactive program).

## How you see notifications

**Banners.** If Hades is not your active app, you get a macOS notification banner, and the pane gets an in-app attention mark. A command banner is titled "Command finished" and reads like "git status — exit 0, 1m 05s". A permission banner is titled with the tab's name and reads like "The assistant wants to use Bash — approve or refuse". A bell banner is titled with the tab's name and reads "A program in this pane rang the bell".

**In-app marks.** If Hades is active but the pane that raised it is in a different tab, you get only the in-app attention mark, with no banner.

**Silent.** If Hades is active and you are looking at the pane that raised the notification, nothing happens.

## Notification sounds

Hades plays two different sounds:

- **Cerberus knock:** For notifications that need your attention (permission prompt, assistant asking a question).
- **Bident strike:** For notifications that something finished (command, assistant reply, bell).

Both sounds are built-in and not adjustable.

## Clicking a banner

Click a notification banner to activate the pane that raised it.

## System Settings

If Hades notifications are not appearing, check System Settings > Notifications and make sure notifications are allowed for Hades. Hades asks for permission on first launch; if you denied it then, you can grant it in System Settings.

See also: [Settings](Settings), [Your data and privacy](Your-data-and-privacy)
