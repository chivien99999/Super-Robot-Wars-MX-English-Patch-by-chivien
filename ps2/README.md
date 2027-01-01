# Super Robot Wars MX (PS2) - English Patch (v1.02)

This is my English translation patch for **Super Robot Taisen MX** (PS2, SLPS-25345).

Looking for the PSP version (**Super Robot Taisen MX Portable**)? See the [main page](../README.md).

> There has been no full playthrough yet, so expect bugs, odd line breaks and lines that still need polish. Please report anything you find (see below).

## Download

The patch comes in two parts because it is too big for one file. Download both from this folder:

- [SRW_MX_PS2_English_Patch_v1.02_part1.zip](SRW_MX_PS2_English_Patch_v1.02_part1.zip)
- [SRW_MX_PS2_English_Patch_v1.02_part2.zip](SRW_MX_PS2_English_Patch_v1.02_part2.zip)

Unzip both into the same folder. The README inside explains how to patch.

## What's new in v1.02

- Numbers no longer jump to the left edge of the screen. This fixes Lv and Morale before a battle, the values and the counter on the unit lists, and the spirit costs and SP. This was a bug in v1.01.
- Change Unit Name: the robot picture moved up, so it no longer covers the text.
- Unit and pilot lists: the column headings no longer run into each other or lose their first letter (like "Parts").
- Unit lists: the faint second set of upgrade marks is gone.
- Series column: long titles now slide inside their column, so they no longer cover the unit names.
- The Series column is back on Pilot Status, Pilot Training and the two pilot search results, where it was missing in v1.01.
- Select Support Units: the weapon icon, weapon name and numbers are evenly spaced and no longer crowd each other.

## Earlier versions

The older versions are still in this folder.

### v1.01

> **Last updated on 24 December 2026.** That download makes an English ISO with MD5 b2c37c64cb64533fe679ff501a0a1627, and patch.bat checks it for you.

- Map supporters: the supporter boxes now line up on a diagonal and widen to fit the longest name, so names like "Federation Soldier" no longer run into the numbers.
- Supporter ammo now shows the real numbers instead of ??/?? (this was wrong in the original game too).
- The words in the Assist menu are now centered.
- Letters no longer get cut off at the edge of a box.
- Battle preview: "Cannot Counter" now fits in its box.
- Level Up, battle rewards, map messages, the enemy panel and Spirit costs now use normal-size text.
- Robot Compendium shows 5 lines per page, and Character Encyclopedia shows 4.
- Weapon lists have more room now that the letter key is gone. Tap SELECT on a letter to see what it means.
- Help: tap SELECT and the menu dims, and a box in the middle of the screen explains the word you are on. Move from word to word with the D-pad, and press SELECT again to close it. Hold SELECT to turn the bottom help line on or off.
- Help texts that were mixed up in the original game are now the right way round (Water and Space on the sortie list, Weapon Name and Power on the support list).
- Weapon list and Weapon Performance: the window is taller, so rows no longer crowd or overlap when combination attacks are listed. Previous and Next no longer overlap, Details no longer sits under the button, and Terrain has its own row.
- Encyclopedia: the entries for Aqua, Hugo and Albero no longer run off the screen.
- Search Spirits, Weapon Upgrade and Learn Skills: the highlight now fits the word.
- Learn Skills: a skill's cost no longer runs into its name.
- Chapter title cards: every card now uses the same letter size.

### v1.0

- First release of the PS2 patch.

## Warnings

- Nobody has played the game start to finish on this patch yet. Keep several save files.
- The patch only works on the original, unmodified Japanese PS2 ISO (SLPS-25345).
- This is the PS2 patch. It does not work on the PSP game, and the PSP patches do not work on this one.
- Tested on the PCSX2 emulator. It has not been tested on a real PS2 yet.
- Save states from other versions of the game may not carry over cleanly. Use memory card saves.
- This repository holds patch files only. It does not contain the game. You need your own copy.

## Bug reports

Please report bugs, typos and anything that looks wrong on my Discord server: https://discord.gg/euYRPdJf69

Please say it is the PS2 version. A screenshot and where it happened (stage or scene) helps me a lot.

## Credits

- redditusernameunavailable on Discord

The patcher uses xdelta 3.1.0 (https://github.com/jmacd/xdelta-gpl).
