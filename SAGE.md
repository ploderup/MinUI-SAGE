# MinUI-SAGE

A small fork of [MinUI](https://github.com/shauninman/MinUI) (archived) for a
kid-friendly Miyoo Mini Plus. Only the menu (`minui.elf`) changes:

- **One list of every game.** The menu opens on an alphabetical list of all
  games from every system folder in `/Roms` (folders stay as they are). No
  system folders, Recently Played, Collections or Tools. Games with the same
  name get their system tag added, eg. "Tetris (GB)" / "Tetris (FC)".
- **Full-screen art.** The selected game's art fills the screen, darkened,
  behind the list. Art lives where MinUI already looks for it:
  `<system folder>/.res/<rom file name>.png` (eg.
  `Roms/Game Boy Advance (GBA)/.res/Pokemon Pinball.gba.png`), or without the
  ROM's extension (`.res/Pokemon Pinball.png`). Any size works: it's scaled to
  cover the screen and the overflow is cropped, so 4:3 images fit exactly.
  Smaller images load faster: 320×240 is stretched to fill the 640×480
  screen. A background thread keeps the art for the four games above and
  below the selection loaded ahead of time, so moving shows it at once; the
  list never waits for a picture to load.
- **No info screen.** A MENU tap on the menu does nothing.
- **Sleeps after 2.5 minutes** of no input on the menu, instead of 30 seconds.

Create an empty file `/.userdata/miyoomini/enable-system-menu` to get MinUI's
normal menu back (systems, Recently Played, Tools, info screen). Full-screen
art stays on.

## Install

Replace `/.system/miyoomini/bin/minui.elf` on the SD card with the one built
by the "build minui.elf (Miyoo Mini)" workflow (Actions → latest run →
`minui-sage-miyoomini` artifact). Keep a copy of the original to go back.

Code changes are marked `MinUI-SAGE` in `workspace/all/minui/minui.c`.
