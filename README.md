# Battle Zone (NVGT port)

Battle Zone is a side-scrolling action game for blind and visually impaired players. There are no graphics; everything is done with sound.

This repository ports [Menelion's fork](https://github.com/Menelion/BattleZone) of the game from the discontinued Blastbay Gaming Toolkit (BGT) to [NVGT](https://nvgt.dev), the NonVisual Gaming Toolkit. Gameplay, levels, sounds and texts are the same as in the BGT version.

## Credits

- The original game, code and sounds are by Carlos Macintosh ([GameMadnessInteractive](https://forum.audiogames.net/viewtopic.php?id=3800)). He holds the copyright.
- The fork with gameplay changes is by Menelion Elensúlë.
- The NVGT port is in this repository.

The upstream repository has no license file. This port is shared under the same terms as the upstream fork. If you are a rights holder and want something changed, please open an issue.

## Running the game

1. Install NVGT 0.90 or newer from [nvgt.dev](https://nvgt.dev).
2. Run the game from source:
   ```
   nvgt battlezone.nvgt
   ```
3. Or build a standalone executable. The `sounds` folder and the user guide are copied next to it:
   ```
   nvgt -c battlezone.nvgt
   ```

Read `user guide.txt` for the full manual. You can also open it from the main menu.

## Controls

| Key | Action |
| --- | --- |
| Left / Right arrows | Move |
| Right Shift | Switch between walking and running |
| Up arrow | Jump |
| Down arrow | Duck (to dodge fireballs) |
| 1, 2, 3, 4 | Sword, gun, booby traps, machine gun |
| Space | Use the selected weapon |
| F1 / F6 / F12 | Catch a falling item on the left / center / right (laptop mode: Tab / Y / Backslash) |
| P | Drink a potion |
| E | Use an evade blades item |
| H, A, L, B, S, T | Speak health and armor, ammo, lives, booby traps, level score, total score |
| Ctrl+P, Ctrl+E, V | Speak potions, evade blades items, whether blade protection is active |
| Ctrl+S | Shop (from level 4) |
| Alt+S | Save the game |
| F3 | Learn the game sounds |
| F8 | Pause |
| Page Up / Page Down | Music volume |
| Home / End | Ambience volume |
| Escape | Leave the game |

The cheats are in `cheats.txt`.

## Audio and speech options

The options menu has two settings that are new in the NVGT port. Both are saved with the other options.

- **3D audio (HRTF):** plays the game's sounds binaurally for headphones. Volume and left/right spread follow the original game, and HRTF adds the direction cues. It is off by default.
- **Speech output:** automatic, screen reader, or SAPI. Automatic uses your screen reader (NVDA, JAWS and others) when one is running, and SAPI otherwise. With a screen reader, the user guide is read line by line with the arrow keys. Screen readers can't report when a sentence has finished, so pauses after spoken messages are timed from the text length. Press Enter or Space to skip them.

## Changes in the NVGT port

### Engine and structure

- All scripts are rewritten for NVGT: new key names, new sound API, and an exact copy of BGT's 1D sound positioning (NVGT 0.90 no longer includes it).
- In BGT, returning to the menu and restarting a level worked by calling functions recursively, so the call stack grew during long sessions. A single game loop now handles this.
- Short sounds play from banks that are loaded in advance, so the game no longer reads files from disk during play. Enemy voices load when an enemy comes within hearing range, as with BGT's sound pool.
- Every loop that waits for a key now calls `wait()`. Without it, NVGT stops reading the keyboard and can freeze.
- A crash on unexpected errors now shows the error and returns to the main menu.

### Bug fixes

- Level 5 boss: the gun now works against the boss (that code could never run before), and boulders no longer rumble in place on the boss level.
- The cheat that lets you evade blades forever now also protects you while you stand still.
- Laptop mode catch keys now work while you jump.
- Ctrl+E, Ctrl+P, Ctrl+S and Alt+S no longer also use an evade item, drink a potion or speak your score.
- Shop: you can buy an item when you have exactly enough points. Armor and evade items are no longer free when you can't pay.
- Boulders and fireballs no longer heal you when your armor is higher than their damage.
- Level 6 now uses its own layout (35 enemies, length 225 and so on) from the start. Before, those values only applied after you died or reached level 7.
- Saving and loading now work. The old save format was read with the wrong fields, so it loaded the wrong difficulty and score. Old BGT saves can't be loaded.
- Loading a game now restores your ammo.
- Starting a new game resets the fireball boss, fireballs and police cars.
- Teleported enemies can be heard again.
- The game can no longer pick an enemy sound file that doesn't exist.
- The instructions menu item opens `user guide.txt`.
- Escape now exits the game from the main menu and goes back to the previous menu from the difficulty, enemy gender and sword sound menus. Before, it did nothing there, and leaving the sword menu without a choice saved an invalid value.
- The debug key C, which showed a call stack, is removed.

## Development

`smoke_test.nvgt` plays every level on every difficulty without keyboard input, including both bosses. It also checks saving, loading and game over, and reports crashes, missing sounds and the longest frame. Audio is muted while it runs:

```
nvgt smoke_test.nvgt
```

## Fork history (Menelion Elensúlë)

- Removed the `maxarmor` restriction.
- Removed the evading blades sound; use V to check blade protection.
- Removed the life loss messages and the bombs.
- An ammo pack in the shop contains 30 ammo.
- Cheats: F4+Enter adds 250 lives, Delete+Z adds 250 armor, and the new Ctrl+Shift+I catches every item automatically.
- A potion restores between 70 and 120 health.
