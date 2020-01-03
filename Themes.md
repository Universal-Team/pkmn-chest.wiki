## Theme folder
- All themes go in a folder in `sd:/_nds/pkmn-chest/themes/`
In a theme you have:
```
│   theme.json
│
└───graphics
    │   arrowBlue.gfx
    │   arrowRed.gfx
    │   arrowYellow.gfx
    │   ballSheet.gfx
    │   boxBgTop.gfx
    │   boxButton.gfx
    │   font.nftr
    │   icon.gfx
    │   infoBox.gfx
    │   keyboardKana.gfx
    │   keyboardKey.gfx
    │   keyboardQWE.gfx
    │   listBg.gfx
    │   menuBg.gfx
    │   menuButton.gfx
    │   menuButtonBlue.gfx
    │   menuIconSheet.gfx
    │   party.gfx
    │   pokemon.combo.gfx
    │   search.gfx
    │   shiny.gfx
    │
    └───box
        │   chest.gfx
        │
        ├───b2w2
        │       16.gfx
        │       17.gfx
        │       18.gfx
        │       19.gfx
        │       20.gfx
        │       21.gfx
        │       22.gfx
        │       23.gfx
        │
        ├───bw
        │       0.gfx
        │       1.gfx
        │       10.gfx
        │       11.gfx
        │       12.gfx
        │       13.gfx
        │       14.gfx
        │       15.gfx
        │       16.gfx
        │       17.gfx
        │       18.gfx
        │       19.gfx
        │       2.gfx
        │       20.gfx
        │       21.gfx
        │       22.gfx
        │       23.gfx
        │       3.gfx
        │       4.gfx
        │       5.gfx
        │       6.gfx
        │       7.gfx
        │       8.gfx
        │       9.gfx
        │
        ├───dp
        │       0.gfx
        │       1.gfx
        │       10.gfx
        │       11.gfx
        │       12.gfx
        │       13.gfx
        │       14.gfx
        │       15.gfx
        │       16.gfx
        │       17.gfx
        │       18.gfx
        │       19.gfx
        │       2.gfx
        │       20.gfx
        │       21.gfx
        │       22.gfx
        │       23.gfx
        │       3.gfx
        │       4.gfx
        │       5.gfx
        │       6.gfx
        │       7.gfx
        │       8.gfx
        │       9.gfx
        │
        ├───hgss
        │       16.gfx
        │       17.gfx
        │       18.gfx
        │       19.gfx
        │       20.gfx
        │       21.gfx
        │       22.gfx
        │       23.gfx
        │
        └───pt
                16.gfx
                17.gfx
                18.gfx
                19.gfx
                20.gfx
                21.gfx
                22.gfx
                23.gfx
```

## theme.json
In a `theme.json` you have the colors that are used for text and some solid color draws

- The colors are **strings**, not numbers, this is so they can be in hex, though decimal number strings will parse correctly too
- The colors are in ABGR15, you can convert from HTML style colors on [this site](http://www.conradshome.com/html2bgr15/)
```json
{
	"CLEAR": "0",
	"WHITE": "0xFBDE",
	"DARKISH_GRAY": "0xBDEF",
	"BLACK": "0x8C63",
	"GRAY": "0xCA52",
	"RED": "0x801E",
	"DARK_RED": "0x800F",
	"BLUE": "0xF800",
	"DARK_BLUE": "0xBC00",
	"LIGHT_GRAY": "0xE739",
	"DARK_GRAY": "0x98C6",
	"DARKER_GRAY": "0x94A5",
	"DARKERER_GRAY": "0x8842"
}