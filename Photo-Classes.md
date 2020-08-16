### Photo.Scanner
```javascript
let scanner = new Photo.Scanner(options)
```
`options` - an object containing configuration properties:
*  `size_x` - horizontal size of scanned photo in pixels (default: `-1` - same as input)
*  `size_y` - vertical size of scanned photo in pixels (default: `-1` - same as input)
*  `keep_aspect` - whether to keep the aspect ratio of image (default: `true`)

All of the above properties can be changed at runtime.<br>Please use very low values for `size_x`/`size_y` if you plan to print the image in terminal with `Ink`.

#### Functions:
```javascript
scanner.scan(filePath)       // Reads local image file and returns its colors in an array.
scanner.parsePixbuf(pixbuf)  // Same as scan, but uses Gdk.Pixbuf as input.
```
Scanned images (colors arrays) can be:
* printed with [Ink.Printer](https://github.com/Rafostar/gjs-ink/wiki/Ink-Classes#inkprinter)
* painted with `printer.getPainted()` and then printed using standard `print()` function