### Ink.TextFont
Type of font displayed in terminal.<br>
Intended for use as value for `font` key.
```javascript
Ink.TextFont.VARIOUS   // auto selected based on provided text
Ink.TextFont.REGULAR
Ink.TextFont.BOLD
Ink.TextFont.DIM
Ink.TextFont.ITALIC
Ink.TextFont.UNDERLINE
Ink.TextFont.BLINK     // blinking text on regular interval
Ink.TextFont.REVERSE   // swap background and foreground colors
Ink.TextFont.HIDDEN
Ink.TextFont.STRIKEOUT
```

### Ink.TextColor
Color of text displayed in terminal.<br>
Intended for use as value for `color` key.
```javascript
Ink.TextColor.VARIOUS  // auto selected based on provided text
Ink.TextColor.DEFAULT  // use default terminal color
Ink.TextColor.WHITE
Ink.TextColor.BLACK
Ink.TextColor.RED
Ink.TextColor.GREEN
Ink.TextColor.YELLOW
Ink.TextColor.BLUE
Ink.TextColor.MAGENTA
Ink.TextColor.CYAN
Ink.TextColor.BROWN
Ink.TextColor.PINK
Ink.TextColor.ORANGE
Ink.TextColor.SALMON
Ink.TextColor.LIGHT_GRAY
Ink.TextColor.DARK_GRAY
Ink.TextColor.LIGHT_RED
Ink.TextColor.LIGHT_GREEN
Ink.TextColor.LIGHT_YELLOW
Ink.TextColor.LIGHT_BLUE
Ink.TextColor.LIGHT_MAGENTA
Ink.TextColor.LIGHT_CYAN
Ink.TextColor.LIGHT_BROWN
Ink.TextColor.LIGHT_PINK
Ink.TextColor.LIGHT_ORANGE
Ink.TextColor.LIGHT_SALMON
```

### Ink.BackgroundColor
Color of background displayed in terminal.<br>
Intended for use as value for `background` key. The available color names are the same as in `Ink.TextColor`. Check [Ink.TextColor](https://github.com/Rafostar/gjs-ink/wiki/Constants#inktextcolor) for reference.