### Photo.Scanner
```javascript
let scanner = new Photo.Scanner(options)
```
`options` - an object containing configuration properties:
*  `size_x` - horizontal size of scanned photo in pixels (default: `-1` - same as input)
*  `size_y` - vertical size of scanned photo in pixels (default: `-1` - same as input)
*  `keep_aspect` - whether to keep the aspect ratio of the image (default: `true`)

All of the above properties can be changed at runtime.<br>Please use very low values for `size_x`/`size_y` if you plan to print the image to terminal with `Ink`.

#### Functions:
```javascript
scanner.scan(filePath)       // Reads local image file and returns its colors in an array.
scanner.parsePixbuf(pixbuf)  // Same as scan, but uses Gdk.Pixbuf as input.
```