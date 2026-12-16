# Feedback sessions

Clickable prototypes used in feedback sessions with farmers. Each session has its own folder with a self-contained `index.html` (no build step, no account needed to open it).

Published with GitHub Pages: <https://shuqi-xiong.github.io/user-testing-sessions/>

## Sessions

| Folder | Topic | Date |
|---|---|---|
| `2026-12-action-marking/` | Marking animals in heat and with health issues as done (options 1, 2, 3, 4, 4.1) | December 2026 |

### Action marking: links

Add these to the end of the session URL:

- `#o=4.1&l=heat`, `#o=2&l=heat` (use `l=health` for the Health list)
- No hash: menu with all options
- `&net=offline` or `&net=error` to show the offline and failure states
- Reload the page to reset the data
- `2026-12-action-marking/qr.html` has a QR code for each option and list, to scan or print

## Adding a session

1. Create a new folder named `YYYY-MM-topic/` with its `index.html`.
2. Add a link to it in the root `index.html` and a row in the table above.

`fonts/` holds Frutiger Next (Regular, Medium, Bold) as web fonts, shared by all sessions. The font is licensed to Datamars for web use; do not reuse it outside Datamars work.

The prototypes contain example data only. No real farm or animal data belongs in this repository.
