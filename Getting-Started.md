To use pkmn-chest you either need a modded DSi, 3DS with Custom Firmware, or any DS with a flashcard. Below you can find installation instructions for all of these, please follow the one that applies to you.

## `.nds` (DSi, Flashcard, and 3DS from TWiLight Menu++)
1. Download the latest [`pkmn-chest.nds`](https://github.com/Universal-Team/pkmn-chest/releases/latest/download/pkmn-chest.nds)
2. Copy `pkmn-chest.nds` wherever you want on your SD card
3. Launch pkmn-chest, if it launches successfully, you're done!
4. If it instead shows a `nitroFSInit() Failed!` error, either use [TWiLight Menu++](https://github.com/DS-Homebrew/TWiLightMenu/releases) or [HBMenu](https://github.com/devkitPro/nds-hb-menu/releases/) or copy `pkmn-chest.nds` to `sd:/_nds/pkmn-chest/pkmn-chest.nds` (make sure to update this file too when updating pkmn-chest)

### hiyaCFW (SDNAND DSi Menu)
To have pkmn-chest show up on your SDNAND DSi Menu when using hiyaCFW requires special steps:
1. Download the latest [`pkmn-chest.nds`](https://github.com/Universal-Team/pkmn-chest/releases/latest/download/pkmn-chest.nds) (If using a nightly, use `pkmn-chest.dsi`)
2. Copy `pkmn-chest.nds` to `sd:/_nds/pkmn-chest/pkmn-chest.nds`
    - Make the folders if they do not exist
3. Download [Title Manager for hiyaCFW](https://github.com/JeffRuLz/TMFH/releases/latest) and copy `tmfh.nds` to your SD card if you don't already have it
4. Open `TMFH` using Unlaunch, TWiLight Menu++, etc
5. Select `Install`
5. Browse to `sd:/_nds/pkmn-chest/pkmn-chest.nds` and choose to `Install as System Title`
    - `Install` will work too, but installing as a system title makes it so that you don't have to worry about the DSi Menu's 25MB limit
6. Your done! When updating remember to both update `pkmn-chest.nds` and reinstall it using TMFH.

## `.cia` (3DS home menu install)
> Note: You should check out Flagbrew's [PKSM](https://github.com/FlagBrew/PKSM) if you would prefer a 3DS mode app with support for 3DS Pokémon games.

You can install pkmn-chest using [Universal-Updater](https://github.com/Universal-Team/Universal-Updater) or manually with the following instructions:
1. Download the latest release [`pkmn-chest.nds`](https://github.com/Universal-Team/pkmn-chest/releases/latest/download/pkmn-chest.nds) and [`pkmn-chest.cia`](https://github.com/Universal-Team/pkmn-chest/releases/latest/download/pkmn-chest.cia)
2. Copy `pkmn-chest.nds` to `sd:/_nds/pkmn-chest/pkmn-chest.nds` and `pkmn-chest.cia` somewhere on your SD where you'll be able to find it
    - Make the folders if they do not exist
3. Use [FBI](https://github.com/Steveice10/FBI) to install `pkmn-chest.cia`
4. You're done! Make sure to update `pkmn-chest.nds` too when updating pkmn-chest

## Language
pkmn-chest will default to your console's currently language. If you don't want to use that language you can change it by pressing <kbd>SELECT</kbd> on the first menu that appears, then changing the language to the one you prefer. If you're not sure what the word for language is in your console's language, here's the full list for languages supported by pkmn-chest:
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
