# debug-mini-games

Debug build of **Mini Games 1.0.0**, built on top of the stable **1.0.7** release.

## What is different

Same 13 games as the stable build, plus an on-page debug panel in the bottom-right corner:

- `version` — debug build id and the stable base it came from
- `game` — which game you opened, or `(menu)`
- `frame` — the game iframe's readyState and document title
- `docSize` — rendered size of the game document
- `viewport`, `uptime`, `jsHeap`, `storage` keys, `userAgent`
- error log — JavaScript errors and unhandled promise rejections with timestamps
- `复制日志 / copy log` — copies the panel text and log to the clipboard for bug reports

The panel is read-only: it never changes game state. Tap the bar to expand or collapse it.

## Files

- `mini-games-debug-1.0.0.html` — the whole thing in one file, works offline
- `index.html` — same content, used as the Pages entry point

## Play

https://usr-terminal-lab.github.io/debug-mini-games/

## Download

https://github.com/usr-terminal-lab/debug-mini-games/releases/latest

Stable build: https://github.com/usr-terminal-lab/mini-games

License: GPL-3.0
