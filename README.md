# debug-mini-games

Debug build **1.0.1** of Mini Games, built on top of the stable **1.0.7** release.

This is a **game** debug panel, not a browser/device inspector. It shows what the game is doing, never the user agent, viewport, JS heap or storage.

## The DEBUG panel

Capsule at the bottom-right corner. Tap it to expand.

- `版本` — build id (`1.0.1-debug`) and the stable base it came from
- `游戏` — which game is open, or `(menu)`
- `状态` — `菜单 / 未开始`, `载入中`, `进行中`, `已结束`
- `游戏状态` — live text read from the running game: messages, guesses, score, timer, progress
- `事件日志` — `open`, `load`, `state` changes, `back`, `error`, with timestamps
- `复制日志` — copies version, game, game state and the log, for bug reports
- `清空` — clears the log

The panel is read-only: it never changes game state.

## Files

- `mini-games-debug-1.0.1.html` — the whole thing in one file, works offline
- `index.html` — same content, used as the Pages entry point
- `mini-games-debug-1.0.1.apk` — Android WebView shell (package `com.usrterminal.minigames.debug`, versionName `1.0.1-debug`, versionCode 9)
- `minigames-debug_1.0.1-1_all.deb` — Debian package, launcher `minigames-debug`, installs side by side with the stable `minigames` package
- `Packages` — flat apt index for the .deb above

## Play

https://usr-terminal-lab.github.io/debug-mini-games/

## Download

https://github.com/usr-terminal-lab/debug-mini-games/releases/latest

## Android APK

Install `mini-games-debug-1.0.1.apk`. Own package id (`com.usrterminal.minigames.debug`) and the same signing key as the stable app, so it installs without uninstalling the stable build.

## Debian / apt

```
sudo apt-get install -y ./minigames-debug_1.0.1-1_all.deb
```

Or as a flat apt source:

```
echo "deb [trusted=yes] https://usr-terminal-lab.github.io/debug-mini-games/ ./" | sudo tee /etc/apt/sources.list.d/minigames-debug.list
sudo apt-get update
sudo apt-get install -y minigames-debug
```

Menu entry "Mini Games (Debug)", or run `minigames-debug`. Files live in `/usr/share/minigames-debug/`.

Stable build: https://github.com/usr-terminal-lab/mini-games

License: GPL-3.0
