# TemPad

A time tracker for the Mac: timers that run side by side, a menu-bar app, a command line, and Claude Code sessions
that track their own time. Your time stays on your Mac.

This repository holds TemPad's releases only, not its source.

## Download

Get `TemPad-<version>.pkg` from [Releases](../../releases/latest). It needs macOS 14 or later on Apple silicon.

Check the download against the release's `SHA256SUMS-<version>.txt`:

```sh
shasum -a 256 -c SHA256SUMS-<version>.txt
```

## Install

The installer isn't notarized by Apple yet, so macOS blocks it the first time:

1. Open the `.pkg`. macOS says it can't check it: press **Done**.
2. System Settings › Privacy & Security › **Open Anyway** (next to the TemPad message), then confirm.
3. Pick the parts (app, `tempad` and `tp` commands, Claude Code plugin) and install.

Remove TemPad with `sudo "/Library/Application Support/TemPad/uninstall.sh"`. It keeps your time in `~/.tempad`.

## Problems and ideas

Open an [issue](../../issues).

## License

TemPad is free to use but not open source: see [LICENSE](LICENSE). The open-source software inside it is listed,
with its licenses, in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
