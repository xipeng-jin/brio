# brio 0.2.0

A redesign of the whole window, plus safer background work.

## Look and feel

- Winc-style layout: the sidebar, editor and panel sit on rounded cards over the window frame, with pill tabs in a 40 pt top bar.
- Built-in Night and Day themes, with stroke icons for files, tools and the status bar.
- Real UI and code fonts (Inter, JetBrains Mono and others when installed), with italic and bold code faces.

## Workbench

- Context menus in the explorer, tabs and editor.
- Confirmation dialogs for destructive actions, including quitting with unsaved files.
- Notifications in the top-right corner for results and errors.
- A settings page for appearance, editor, files and modules.
- Release notes like these after each update (Help: Release Notes).
- Help: Check for Updates downloads signed builds with the system `curl` and refuses any file whose signature or SHA-256 does not match.

## Safer by default

- Git push, pull and fetch, and formatters, run in the background with timeouts, so the window never freezes.
- Replace All in project search shows the match count and asks before changing files on disk.
- A project's run configurations, plugins, and tool or shell settings stay off until you trust the folder.
