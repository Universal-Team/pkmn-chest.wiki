In a `theme.json` you have the colors that are used for text and some solid color draws

- The colors are **strings**, not numbers, this is so they can be in hex, though decimal number strings will parse correctly too
- The colors are in ABGR15, you can convert from HTML style colors on [this site](http://www.conradshome.com/html2bgr15/)

Example:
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