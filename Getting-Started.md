To use pkmn-chest you either need a DSi with Custom Firmware, 3DS with Custom Firmware, or any DS with a flashcard, below you can find installation instructions for all of these, please follow the one that applies to you.

DSi / Flashcard
---
1. Download the latest release's `pkmn-chest.nds` file from [here](https://github.com/Universal-Team/pkmn-chest/releases/latest)
2. Put the `pkmn-chest.nds` file wherever you want on your SD card
3. Launch pkmn-chest, if it launches successfully, you're done!
4. If it instead shows a `nitroFSInit() Failed!` error, either use [TWiLight Menu++](https://github.com/DS-Homebrew/TWiLightMenu/releases) or [HBMenu](https://github.com/devkitPro/nds-hb-menu/releases/) (something that supports argv) or place a copy `pkmn-chest.nds` in `sd:/_nds/pkmn-chest/pkmn-chest.nds` (make sure to update this when updating pkmn-chest incase any of the files stored in NitroFS were updated)

3DS
---
For 3DS you can either run pkmn-chest from a DSi mode homebrew launcher (such as [TWiLight Menu++](https://github.com/DS-Homebrew/TWiLightMenu)) or install it to your home menu with a `.cia`. You also have the option of using Flagbrew's [PKSM](https://github.com/FlagBrew/PKSM) if you would prefer a 3DS mode Pokémon manager with support for 3DS Pokémon games.

If you would like to run pkmn-chest from a DSi mode homebrew launcher, please use the `DSi / Flashcard` instructions above.

Otherwise, you can install pkmn-chest using [Universal-Manager](https://github.com/Universal-Team/Universal-Manager) or use the following instructions to run install it with a cia:
1. Download the latest release's `pkmn-chest.nds` file and `pkmn-chest.cia` from [here](https://github.com/Universal-Team/pkmn-chest/releases/latest)
2. Place `pkmn-chest.nds` in `sd:/_nds/pkmn-chest/pkmn-chest.nds` and `pkmn-chest.cia` somewhere on your SD where you'll be able to find it
3. Use `https://github.com/Steveice10/FBI` to install `pkmn-chest.cia`
4. You're done! (remember to make sure to update the `pkmn-chest.nds` file when updating pkmn-chest incase any of the files stored in NitroFS were updated)
