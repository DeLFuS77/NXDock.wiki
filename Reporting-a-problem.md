# Reporting a problem

NXDock is a beta that has not been tested in depth yet, so it may still have bugs and errors, and every report
helps, however small. Open an
[issue](https://github.com/DeLFuS77/NXDock/issues/new/choose) and choose **Bug report**. Questions are also welcome on
[Discord](https://discord.gg/acQVZSEBR).

> **Never share keys.** `prod.keys`, `title.keys`, the key of a paired console or any console key are not needed and
> must not be posted. Check logs and screenshots before posting them. Security problems are reported privately: see
> [SECURITY.md](https://github.com/DeLFuS77/NXDock/blob/main/SECURITY.md).

## What to send

- **The version of NXDock**, shown in Settings › Look for a new version.
- **Where you were installing from:** the library app, the SD card or a USB disk, MTP, NS-USBloader or a shop.
- **The console:** its firmware, the version of Atmosphère, emuMMC or not, and the SD card or the internal memory.
- **How NXDock was opened:** from the HOME menu shortcut, holding R on a game, or from the Album.
- **The file:** its format (NSP, NSZ, XCI, XCZ) and whether it is a game, an update or a DLC. The name of the game is
  not needed.
- **The version of Switch Library Manager Web**, when installing from it (at the bottom of every page).
- **What happened:** what you did, what you expected and what happened instead, with the code NXDock shows under the
  error. A screenshot helps: press the capture button and copy it from the Album.
- **The logs** below.

## The logs

| File | When it helps |
|---|---|
| `sdmc:/switch/NXDock/install.log` | Any install. Send its last lines, from the start of the install that failed. |
| `sdmc:/switch/NXDock/history.tsv` | The line of the install that failed. |
| `sdmc:/switch/NXDock/link.log` | Pairing, or NXDock not finding the library app. |
| `sdmc:/switch/NXDock/compress.log` | Compress games. |
| `sdmc:/atmosphere/crash_reports/` | When NXDock closed by itself or the console showed an error: the newest `.log` file, from the time it happened. |

To copy them to a computer, take the SD card out and read it on the computer.

## After reporting

You may be asked for more details or to try a test version. When the problem is fixed, the issue says in which
version, and the changelog thanks whoever reported it.
