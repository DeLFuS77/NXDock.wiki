# Using NXDock

A walk through each tab. Everything works with the buttons and with the touch screen: tap a tab, a filter, a cover or
a button of the bottom bar, drag to scroll, hold a cover for its quick menu, slide sideways to change the tab and pull
down to read the library again. L and R change the tab.

## The first time

A wizard asks for the language, the theme and the animations, connects to your library app, and asks where to
install by default, what the page of a game ticks, the notices and the saver mode. Every step can be skipped, and the
wizard can be repeated from Settings. Pairing with the library app is explained in the
[README](https://github.com/DeLFuS77/NXDock#pairing-with-the-library-app).

## Library

The games of your library app as a grid of covers. The screen takes the colours of the game in focus, shown in a
panel on the right or in large under the covers (Settings › Game in focus).

- **Filters** on top: all, not installed, installed, with an update, with DLC.
- **Search** with the console's keyboard.
- **Long libraries:** the A–Z bar on the right edge (tap it or drag along it), the right stick to jump a letter, and
  − for Options: order by name, size, recently added or not installed first, and Update all.
- **Update all** installs every newer update the library has for what is on the console, each where its game is,
  after a question with the list.

## The page of a game

Its cover, version, format, size, the firmware it needs and what the console has.

- Tick the game, its newest update and the DLC (what is missing comes ticked), choose the SD card or the internal
  memory with ZL and ZR, and see the room left after. The internal memory is used only for that install; the next
  one goes back to the SD card.
- **Install** adds them to the queue.
- **Check** reads an installed game and compares every part with its SHA-256; **Repair** then downloads only the
  damaged parts.
- **Another version** puts an older update in place of the installed one, all or nothing.
- X opens the cheats and mods of an installed game.

Before an update, a repair, a removal or another version, the save of the game is copied to your library app. If
the copy fails, NXDock asks before going on.

## Queue

The game being installed, large, with its four stages: network, decompress, write and check. The queue goes on while
you browse, shown as a small pill at the bottom.

- At the end: a notice, a soft sound and two gentle pulses of rumble.
- − turns the screen off while it works; any button or touch lights it again.
- The library app shows the queue live and can pause or cancel it; the console asks before cancelling.
- If the console goes off in the middle, the next time NXDock offers to go on where it stopped, or to discard what was
  written. Nothing is registered until an install ends, so the console is never left with half a game.

## Installed

- **In the console:** every game on the console, with a filter for those that miss an update or a DLC, also games
  that are not in your library (from the list of versions of titledb). A on a part shows its details: its ticket,
  keys and the firmware it needs. From there its ticket can be put back from the library, and the version the
  console asks for can be dropped.
- **This session:** what NXDock installed since it opened, which can be undone one by one or all at once.
- **History:** every install with its time, speed and result. A failed install says what happened and what to do,
  with a code to look up.

## More

| Tile | What it does |
|---|---|
| SD or USB disk | The files of the SD card or a USB disk (FAT32 or exFAT). Install games, split files included. Y marks files and folders (hold Y for a range, ZL for all); − opens a menu to install what a folder holds, copy, cut and paste, rename, make a folder, see properties and delete. The folders of the system have a lock and are never deleted, renamed or moved. Files can be deleted once they install well. |
| From the computer (MTP) | Drag games to the SD card or internal memory folder: each installs as it arrives. Other folders, read only and each with a switch: the installed games as NSP (copying one dumps it), the saves as a zip for each game and user, the Album and a USB disk. |
| NS-USBloader | Install from a computer over the USB cable. |
| Shops | Open a shop of the kind of Tinfoil and Ownfoil as another library. |
| Saves | The saves of each game: a user's, the console's or BCAT. Copy one or all to your library app (or to the SD card without one), restore a copy (the save it replaces is copied first), or delete a save after a copy. Settings can copy them by themselves every few days. |
| Space and dumps | Clean leftovers, archive games, move a game between the SD card and the internal memory, plan the queue, dump the game card or an installed game, check the SD card (fake cards, parts that fail, the real speed) and [Compress games](Compress-games). |
| Cheats and mods | The cheats your library has for the version on the console, and `.zip` mod packages with a switch each. Removing a mod takes away only what it wrote. |
| Turn the screen off | The screen goes off while the queue installs; any button or touch lights it again. |

Everything that installs goes to the same queue, all or nothing.

## Settings

- **Library:** the library app NXDock is paired with, Forget this library, sharing what is installed with the library
  app, updates at start, what is missing for games not in the library, and the speed test (the network with 1, 2 and
  4 connections, and the SD card apart).
- **Installing:** where to install, what the page of a game ticks, the copy of a save before changing a game, copies
  of saves by themselves, the screen while installing and Compress games.
- **Notices:** the effect when the queue ends, the low battery notice and a message to the phone when the queue
  ends.
- **Look:** language, theme, style, sounds, animations, the game in focus and vibration on touch.
- **NXDock:** look for a new version, say at start when one is out, and go back to the version before. A new version
  is put in place only after its signature is checked.
- **HOME menu:** a shortcut that opens NXDock from the HOME menu with all the memory of a game, so it installs
  faster than from the Album. It is made on the console, to the SD card, and needs sigpatches like any homebrew
  shortcut. Made again, it is updated; it can be removed.
- **Connect by hand:** the address and the key of the library app, for an app outside your network or behind a proxy.

### Styles

Settings › Look › Style dresses NXDock in one of four styles, the same as the colours of NXPress. Each one works with
the light and the dark theme:

- **NXDock:** its own blue, with a slow blue and violet light behind.
- **RuneStone:** old stone with runes that light up, and a cyan that glows; parchment in the light theme.
- **Vampire:** a cold night of full moon, with clouds, bare branches and embers rising.
- **Huntress:** armour in deep space, with the green of a visor, marked corners, stars and titles in capitals.

With the row Style in focus, the four styles show as cards with a small picture of each: tap one, or press left and
right. The change shows at once and is kept for the next time. A style changes the background, the panels, the
frames, the main colour (focus, buttons and progress) and the opening; green, orange and red still mean done, a
warning and an error. With gentle animations, or none, the scene of a style stays still.
