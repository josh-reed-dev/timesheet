# Timesheet

A static page that shows Josh's tracked hours. It holds no data: the page reads `time/summary.json`, and `time/blocks.json` when a day is opened, from a private repo in the browser, using a read-only GitHub token the viewer pastes in (kept in that browser's local storage).
