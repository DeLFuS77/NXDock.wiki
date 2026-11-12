# Compatibility

## Consoles

- Any Nintendo Switch that runs homebrew with [Atmosphère](https://github.com/Atmosphere-NX/Atmosphere).
- An emuMMC is recommended. NXDock warns before the first install when it is not on one, or when the console can
  reach Nintendo's servers (no 90DNS or DNS block).
- **Firmware:** the ones your Atmosphère supports. Each game says the firmware it needs, and NXDock warns before
  installing a game the console is too old for, or one whose keys the console does not have yet.
- **Sigpatches:** not needed to install, but most of your own copies need them to start, as with any installer.
  Compressed games and the HOME menu shortcut always need them. NXDock never installs sigpatches nor firmware.
- **Memory:** NXDock works from the Album, but with little memory: its network buffers are smaller and it installs
  more slowly. Open it from its HOME menu shortcut or by holding R while opening a game.

Emulators can show NXDock's interface, but they cannot install with it.

## Files

| Format | Installs | Notes |
|---|---|---|
| NSP | Yes | Games, updates and DLC. |
| NSZ | Yes | Solid and block compression; blocks are decompressed on three threads. |
| NSZ of NXPress (NCZSECT2, NCZSECT3) | Yes | The extra compression of [NXPress](https://github.com/DeLFuS77/NXPress), installed as it is. |
| XCI | Yes | Read from its first bytes, whatever its name. |
| XCZ | Yes | Also with the extra compression of NXPress. |
| Split files | Yes | Parts of a file cut for FAT32 (`00`, `01`…), on the SD card or a USB disk. |
| NUP | No | The format of Switch 2 games is not installed by NXDock. |

## Where it installs from

| Source | Notes |
|---|---|
| [Switch Library Manager Web](https://github.com/DeLFuS77/switch-library-manager-web) | 2.0.5 or newer, with **Install over the network** turned on. 2.0.6 or newer prepares large libraries faster. |
| SD card | Any folder. |
| USB disk | FAT32 and exFAT. NTFS and EXT4 are not read. |
| Computer over MTP | Any computer with an MTP client: the file manager of Windows and of most Linux desktops, or an MTP app on macOS. |
| Computer over USB | [NS-USBloader](https://github.com/developersu/ns-usbloader), in its Tinfoil mode. |
| Shops | Indexes of the kind of Tinfoil and Ownfoil: plain, zstd, zlib and encrypted. |

## Languages

English, Spanish, French, German, Italian, Portuguese, Dutch, Russian, Japanese, Korean and Chinese. The console's
language is used unless another is chosen.

## Tested

NXDock is a beta: each release is tested with DBI as a reference, but not yet on many consoles, firmware and setups.
Your results are welcome: say what works and what does not on [Discord](https://discord.gg/acQVZSEBR) or in an
[issue](https://github.com/DeLFuS77/NXDock/issues/new/choose).
