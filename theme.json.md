In a `theme.json` you have the colors that are used for text and some solid color draws

- The colors are **strings**, not numbers, this is so they can be in hex, though decimal number strings will parse correctly too
- The colors are in ABGR15, you can convert from HTML style colors on [this site](http://www.conradshome.com/html2bgr15/)
- The colors are in the order they are in the palette, so the groups of 4 with each CLEAR are a font palette's worth

Example:
```json
{
    "CLEAR": "0",
    "WHITE": "0xFBDE",
    "DARKISH_GRAY": "0xBDEF",
    "LIGHT_GRAY": "0xE739",
    "CLEAR2": "0",
    "BLACK": "0x8C63",
    "GRAY": "0xCA52",
    "DARK_GRAY": "0x98C6",
    "CLEAR3": "0",
    "RED": "0x801E",
    "DARK_RED": "0x800F",
    "DARKER_GRAY": "0x94A5",
    "CLEAR4": "0",
    "BLUE": "0xF800",
    "DARK_BLUE": "0xBC00",
    "DARKERER_GRAY": "0x8842"
}