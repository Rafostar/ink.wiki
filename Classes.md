### Ink.Printer
```javascript
let printer = new Ink.Printer(options)
```
`options` - an object containing configuration properties:
*  `font` - font to use for printed text ([Ink.TextFont](https://github.com/Rafostar/gjs-ink/wiki/Constants#textfont) - single or array)
*  `color` - color to use for printed text ([Ink.TextColor](https://github.com/Rafostar/gjs-ink/wiki/Constants#textcolor))
*  `background` - color to use for background of printed text ([Ink.BackgroundColor](https://github.com/Rafostar/gjs-ink/wiki/Constants#backgroundcolor))

All of the above properties can be changed at runtime.

#### Functions:
```javascript
printer.print(arguments)      // Prints styled text into `stdout`.
printer.printerr(arguments)   // Prints styled text into `stderr`.
printer.getPainted(arguments) // Returns styled text as string.
```
`arguments` - one or more values in either `String` or `Array` type.