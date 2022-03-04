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
pkmn-chest will default to your console's currently language. If you don't want to use that language you can change it by pressing <kbd>SELECT</kbd> on the first menu that appears, then changing the language to the one you prefer. If you're not sure what the word for language is in your console's language, here's a table of all languages supported by pkmn-chest:
| Language name                           | English name          | The word "language"              |
| ----------------------------------------| --------------------- | -------------------------------- |
| <span lang="id">Bahasa Indonesia</span> | Indonesian            | <span lang="id">Bahasa</span>    |
| <span lang="de">Deutsch</span>          | German                | <span lang="de">Sprache</span>   |
| English                                 | English               | Language                         |
| <span lang="es">Español</span>          | Spanish               | <span lang="es">Idioma</span>    |
| <span lang="fr">Français</span>         | French                | <span lang="fr">Langue</span>    |
| <span lang="it">Italiano</span>         | Italian               | <span lang="it">Lingua</span>    |
| <span lang="lt">Lietuvių</span>         | Lithuanian            | <span lang="lt">Kalba</span>     |
| <span lang="hu">Magyar</span>           | Hungarian             | <span lang="hu">Nyelv</span>     |
| <span lang="pl">Polski</span>           | Polish                | <span lang="pl">Język</span>     |
| <span lang="pt-PT">Português</span>     | Portuguese            | <span lang="pt-PT">Idioma</span> |
| <span lang="ro">Română</span>           | Romanian              | <span lang="ro">Limbă</span>     |
| <span lang="tr">Türkçe</span>           | Turkish               | <span lang="tr">Lisan</span>     |
| <span lang="ru">Русский</span>          | Russian               | <span lang="ru">Язык</span>      |
| <span lang="zh-CN">中文 (简体)</span>       | Chinese (Simplified)  | <span lang="zh-CN">语言</span>     |
| <span lang="zh-TW">中文 (繁體)</span>       | Chinese (Traditional) | <span lang="zh-TW">語言</span>     |
| <span lang="ja">日本語</span>              | Japanese              | <span lang="ja">言語</span>        |
| <span lang="ko">한국어</span>              | Korean          | <span lang="ko">언어</span>        |
