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
- `mini-games-debug-1.0.0.apk` — Android WebView shell (package `com.usrterminal.minigames.debug`, versionName `1.0.0-debug`, versionCode 8)
- `minigames-debug_1.0.0-1_all.deb` — Debian package, launcher `minigames-debug`, installs side by side with the stable `minigames` package
- `Packages` — flat apt index for the .deb above

## Play

https://usr-terminal-lab.github.io/debug-mini-games/

## Download

https://github.com/usr-terminal-lab/debug-mini-games/releases/latest

## Android APK

Install `mini-games-debug-1.0.0.apk`. It uses its own package id (`com.usrterminal.minigames.debug`) and the same signing key as the stable app, so it can be installed without uninstalling the stable build.

## Debian / apt

One-line install:

```
sudo apt-get install -y ./minigames-debug_1.0.0-1_all.deb
```

Or use this repository as a flat apt source:

```
echo "deb [trusted=yes] https://usr-terminal-lab.github.io/debug-mini-games/ ./" | sudo tee /etc/apt/sources.list.d/minigames-debug.list
sudo apt-get update
sudo apt-get install -y minigames-debug
```

Run it from the menu entry "Mini Games (Debug)" or with `minigames-debug`. Files live in `/usr/share/minigames-debug/`.

Stable build: https://github.com/usr-terminal-lab/mini-games

License: GPL-3.0
