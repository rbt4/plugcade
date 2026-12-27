# Plugcade

Put your classic games on a USB drive and play them on a Windows computer from one big, simple screen. Nothing to install, no internet needed, and under 25 KB.

**[Try the demo](https://rbt4.github.io/retrolauncherusb/#play-live)** · **[Download](https://rbt4.github.io/retrolauncherusb/downloads/Plugcade-Core-0.4-alpha.zip)** · [Checksum](https://rbt4.github.io/retrolauncherusb/downloads/Plugcade-Core-0.4-alpha.sha256.txt)

![The Plugcade website: a cartoon computer and a Plugcade USB stick](docs/preview.png)

## What it does

- **Kid Mode.** Big covers, arrow keys, Enter to play. It can say the game's name out loud and show a help card you write.
- **26 systems,** from DOS and NES to PlayStation 1. See the [full list](launcher/PLATFORMS.txt).
- **Tidy importing.** Drop files into a folder, or point it at a collection you already have. Your originals are never moved or deleted.
- **Saves that travel.** Each game gets its own save folder, with a daily backup that keeps the newest three.

Plugcade starts games in emulators. It does not include games, emulators or BIOS files: you add your own, and only use games you have the right to use.

## Quick start

1. Unzip the download onto a USB drive or any folder.
2. Open `START_PLUGCADE.bat` and choose your systems.
3. Put a portable emulator for each system in `Emulators\SYSTEM`.
4. Put games in `DROP_GAMES_HERE\SYSTEM` and import them.
5. Switch to Kid Mode and play.

The [launcher guide](launcher/README.txt) covers emulator settings, disc games and saves.

## Status

Version 0.4 is an early alpha. The automated tests pass, but it has not been tested widely on real Windows computers, so keep another copy of your games and saves. Windows 98 support is experimental.

Kid Mode is a simpler screen, not a parental control.

## For developers

| Folder | What is in it |
| --- | --- |
| `launcher/` | The launcher: one HTA file with no dependencies, plus starter scripts |
| `web/` | The website. Open `index.html` to preview it |
| `tests/` | `node tests/launcher-smoke.js` runs the launcher against sample games |

[How it is put together](docs/ARCHITECTURE.md). Pushing to `main` tests the launcher, builds the ZIP and publishes the site.

## License

[MIT](LICENSE). Third-party components keep their own licenses.

If you like it, [star it on GitHub](https://github.com/rbt4/retrolauncherusb). It helps other people find it.
