# Feedback sessions

Clickable prototypes used in feedback sessions with farmers. Each session has its own folder with a self-contained `index.html` (no build step, no account needed to open it).

Published with GitHub Pages: <https://shuqi-xiong.github.io/user-testing-sessions/>

## Sessions

| Folder | Topic | Date |
|---|---|---|
| `2026-12-action-marking/` | Marking animals in heat and with health issues as done (split buttons under each card) | December 2026 |

### Action marking: links

Add these to the end of the session URL:

- `#l=heat` for the Heat list, `#l=health` for the Health list (older links with `o=4.1&` still work)
- Add `&v=2` for version 2, built after the first session (new icons, a first-use hint, Do not breed on the animal page, a clearer card/list switch). Without it you get version 1, as tested in December 2026
- No hash: menu with both versions and lists
- `&net=offline` or `&net=error` to show the offline and failure states
- Reload the page to reset the data
- `2026-12-action-marking/qr.html` has a QR code for each list, to scan or print

The prototype started with five options (1, 2, 3, 4, 4.1). Only 4.1 was kept; the others are in the git history before the commit that removed them.

## Adding a session

1. Create a new folder named `YYYY-MM-topic/` with its `index.html`.
2. Add a link to it in the root `index.html` and a row in the table above.

`fonts/` holds Frutiger Next (Regular, Medium, Bold) as web fonts, shared by all sessions. The font is licensed to Datamars for web use; do not reuse it outside Datamars work.

The prototypes contain example data only. No real farm or animal data belongs in this repository.
