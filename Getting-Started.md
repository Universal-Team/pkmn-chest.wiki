To use pkmn-chest you either need a DSi with Custom Firmware, 3DS with Custom Firmware, or any DS with a flashcard, below you can find installation instructions for all of these, please follow the one that applies to you.

## `.nds` (DSi, Flashcard, and 3DS from TWiLight Menu++)
1. Download the latest release's `pkmn-chest.nds` file from [here](https://github.com/Universal-Team/pkmn-chest/releases/latest)
2. Put the `pkmn-chest.nds` file wherever you want on your SD card
3. Launch pkmn-chest, if it launches successfully, you're done!
4. If it instead shows a `nitroFSInit() Failed!` error, either use [TWiLight Menu++](https://github.com/DS-Homebrew/TWiLightMenu/releases) or [HBMenu](https://github.com/devkitPro/nds-hb-menu/releases/) (something that supports argv) or place a copy `pkmn-chest.nds` in `sd:/_nds/pkmn-chest/pkmn-chest.nds` (make sure to update this when updating pkmn-chest incase any of the files stored in NitroFS were updated)

## `.cia` (3DS home menu install)
*Note: You should check out Flagbrew's [PKSM](https://github.com/FlagBrew/PKSM) if you would prefer a 3DS mode Pokémon manager with support for 3DS Pokémon games.*

You can install pkmn-chest using [Universal-Updater](https://github.com/Universal-Team/Universal-Updater) or use the following instructions to run install it with a cia:
1. Download the latest release's `pkmn-chest.nds` file and `pkmn-chest.cia` from [here](https://github.com/Universal-Team/pkmn-chest/releases/latest)
2. Place `pkmn-chest.nds` in `sd:/_nds/pkmn-chest/pkmn-chest.nds` and `pkmn-chest.cia` somewhere on your SD where you'll be able to find it
3. Use [FBI](https://github.com/Steveice10/FBI) to install `pkmn-chest.cia`
4. You're done! (remember to make sure to update the `pkmn-chest.nds` file when updating pkmn-chest incase any of the files stored in NitroFS were updated)

## Language
pkmn-chest will default to your console's currently language. If you do not prefer to use that language you can change it by pressing <kbd>Select</kbd> on the first menu that appears, then changing the language to the one you prefer. If you're not sure what the word for language is in your console's language, here's the full list for languages supported by pkmn-chest:
- Deutsch (German): Sprache
- English (English): Language
- Español (Spanish): Idioma
- Français (French): Langue
- Bahasa Indonesia (Indonesian): Bahasa
- Italiano (Italian): Lingua
- Lietuvių (Lithuanian): Kalba
- Polski (Polish): Język
- Português (Portuguese): Idioma
- Русский (Russian): Язык
- 中文 (简体) (Chinese (Simplified)): 语言
- 中文 (繁體) (Chinese (Traditional)): 語言
- 日本語 (Japanese): 言語
- 한국어 (Korean): 언어 (Shows as `Language` in app currently)
