Minos mode makes the assistant plan the work and judge the results, while a worker called the Shade does the actual typing.

## What it does

Minos breaks a request into slices—a slice is one piece of work—and runs them one at a time. For each slice, a Shade worker (you choose which AI, Local, Codex, or Claude) types the code or changes. After each slice finishes, Minos judges whether it did the job right. Slices can be approved, sent back for rework, or stopped if they go wrong. Hades never changes your git branch.

## Turning it on

1. Open Settings (⌘,) and go to the Assistant tab.
2. In the "Plan mode" section, toggle "Minos mode" on.
3. Type `/minos` in the input row to start a new planning session.

With the "Minos mode" toggle off, new panes start plain, and `/minos` still turns Minos mode on in the pane you type it in.

You can also type `/minos <request>` to turn it on and send your request in one step, or `/plan <request>` (an alias for `/minos`).

With the Settings toggle on, every new pane starts already in Minos mode. Type `/minos off` in a pane to opt out of that one pane without turning the setting off.

## The loop, step by step

### Plan card appears

When you type `/minos <request>` or send your first question in Minos mode, the assistant records a plan. A plan card appears showing:

- A title line: "Minos · N slice(s)", or "Minos · milestone 2 · N slice(s)" if you are on your second milestone.
- One row per slice, with an ordinal, the files it will touch, the goal (first sentence), and an acceptance command.
- Two pills: "Approve" and "Refuse".
- A hint line: "1 · 2 or ←/→ and Enter · esc refuses".

### You review and approve

Read the slices. If they look right, click "Approve" (or use the keys from the hint line). If not, press Esc or click "Refuse" to stop the work and drop the plan.

### Slices run one at a time

After you approve, each slice runs in order. Underneath the card, each slice appears as a background task line. The card title updates: "Minos approved · N slices · slice K running" or "… slice K reworking (round R)".

### Review card appears

When all slices have results, Minos judges them. A review card shows:

- Title: "Minos judged · 2 accepted · 1 rework · 1 stopped" (an example).
- One row per slice: the slice number, whether it was accepted, reworked, or stopped, a quality score (1–5), and findings.
- Green rows are accepted, yellow are reworked, red are stopped.
- A hint line telling you the next step.

### You decide what happens next

- **Accepted slices** are done. An "accept" on a slice that changed files outside its file list becomes a rework.
- **Rework slices** go back to the worker for another round.
- **Stopped slices** are the ones where a rework came in the last round, or the planner recorded no verdict. Answer the question in a new turn, or type `/minos off` to end planning.

Reviews repeat until every slice is accepted or stopped.

### Milestone closes

When every slice is accepted or stopped, the card title reads "Minos done · N accepted · M stopped" and the review turn's closing line says in words what Minos would do next, or that your ask is met. Nothing runs from that line, and nothing starts the next milestone by itself. Answer it in words, or type `/minos off` to end Minos mode.

## The "Minos delivered" card

After each milestone closes, a delivery card summarizes what was done:

- **Title:** "Minos delivered · milestone N · K slice(s)" plus elapsed time and the Shade provider.
- **Rows:**
  - "you asked · <your first sentence>".
  - Per slice: "slice N · accepted|stopped · quality Q/5".
  - Files changed (new, changed, or deleted), with line counts. Click "show N more files" to see all.
  - The acceptance test results (passed, failed, or not run).
  - Findings from the review (decisions Minos had to make, changes outside the file list, work left outstanding).
- **"try it" chip:** Click it to fill the input row with the recorded command (the last slice's acceptance command). It never runs anything.
- **⌘-click files:** Opens the file in the [Editor](The-editor-window). A plain click does nothing.

Earlier milestones' delivery cards stay on screen and remain readable.

## Choosing the Shade worker

In Settings › Assistant › "Plan mode" section:

1. Use the "Shade worker" segmented control to pick Local, Codex, or Claude.
2. Pick a model under it. Empty means the provider's own default. A Local worker must have a model name.

Claude runs as a non-interactive program. Codex runs sandboxed to the workspace with approvals off. A Local worker's server must be on your own machine or Tailscale. A worker that cannot start fails its slice, and the loop moves on.

## Pre-approving milestones

The first plan always waits for you to click "Approve". After that, you can turn on "Pre-approve milestones" in Settings › Assistant › "Plan mode" section so that later milestones start without approval.

This works only if your Permission mode is "Full access" (also in Settings › Assistant). If not, the toggle is greyed out.

When on, a later milestone started by a message you type begins on its own, with " · pre-approved" in the title. Esc or `/minos off` stops the work.

## Where plans are saved

Plans are saved per project (a Minos thread inside a folder):

- **In a git repository:** `<repo root>/.hades/minos/<project name>/`
- **Outside a repository:** `~/.hades/minos/<folder key>/<project name>/` (the folder key is the folder's path with every non-alphanumeric character replaced by "-")

The project name comes from the first five words of your first request (lowercased, joined with hyphens).

Inside the project folder:

- `plan-N.md` — written when a plan lands.
- `review-N-R.md` — results from each review round.
- `delivered-N.md` — written when the milestone closes.
- `brief.md` — the running project memory, updated as you work.

Handoff summaries also go to `<repo>/.hades/handoffs/` (in a repo) or `~/.hades/handoffs/` (outside one).

Turning `/minos` on in a thread with no project loads the newest project brief for that folder, showing "project loaded from <path>".

Hades does not touch your git branch, HEAD or index. It does write a `.hades` folder into your repository; whether to commit or ignore it is up to you.

## Limits

- At most 6 slices per plan. Bigger requests need a second milestone.
- At most 8 files per slice.
- At most 2 rounds per slice (one try and one rework). After that, failed slices stop.
- Acceptance commands run for up to 600 seconds.
- A plan running while another one is sent will replace it and cancel its workers. The earlier plan's work stays saved.

## Requirements

The planner must be Claude. If your Assistant provider is set to Local, Codex, or Apple FM, you'll see "Minos mode needs Claude as the planner for now; this pane's provider is <Provider>". Change the Assistant provider to Claude Code, or keep one pane on Claude and use `/minos` there.

See also: [Assistant](The-assistant), [Settings](Settings), [Background-tasks](Background-tasks)
