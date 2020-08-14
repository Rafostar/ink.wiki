### Ink.colorFrom256
```javascript
Ink.colorFrom256(number)
```
Returns a string color code representing selected color from 256 color palette.

Meant for use as a value for `printer.color` or `printer.background` property.

#### 256 Color Palette Preview
Use values from this palette preview to get a corresponding colors with above function.
<p align="center">
<img src="https://raw.githubusercontent.com/Rafostar/gjs-ink/media/images/palette256.png">
</p>

### Ink.colorFromRGB
```javascript
Ink.colorFromRGB(red, green, blue)
```
Returns a string color code with corresponding "True Color" value (16M colors). Arguments should represent each color value in form of number from `0` to `255`. Pass either 3 separate values or an array.

Meant for use as a value for `printer.color` or `printer.background` property.