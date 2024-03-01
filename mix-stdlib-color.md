# Standard library - `color`

Module:
```
module color   // since PR 1085
  // Types
  type t

  // Create colors from components
  def SRGB_unit : number -> number -> number -> t
  def SRGBA_unit : number -> number -> number -> number -> t
  def SRGB_8bit : number -> number -> number -> t
  def SRGBA_8bit : number -> number -> number -> number -> t
  def LinRGB : number -> number -> number -> t
  def LinRGBA : number -> number -> number -> number -> t
  def HSL : number -> number -> number -> t
  def HSLA : number -> number -> number -> number -> t
  def HWB : number -> number -> number -> t
  def HWBA : number -> number -> number -> number -> t

  // Import and export
  def importSRGB_unit : data -> t
  def importSRGB_8bit : data -> t
  def importLinRGB : data -> t
  def importHSL : data -> t
  def importHWB : data -> t
  def exportSRGB_unit : t -> { red:number, green:number, blue:number, alpha:number }
  def exportSRGB_8bit : t -> { red:number, green:number, blue:number, alpha:number }
  def exportLinRGB : t -> { red:number, green:number, blue:number, alpha:number }
  def exportHSL : t -> { hue:number, sat:number, light:number, alpha:number }
  def exportHWB : t -> { hue:number, white:number, black:number, alpha:number }

  // Conversion
  def toSRGB : t -> t
  def toLinRGB : t -> t
  def toHSL : t -> t
  def toHWB : t -> t

  // Parsing and printing
  def parseHex : string -> t
  def formatHex : t -> string
  def formatCSS : t -> string

  // Mixing colors
  def add : t -> t -> t
  def sub : t -> t -> t
  def blend : t -> t -> number -> t
  def blendMany : array([t, number]) -> t

  // Adjusting brightness and black/white tone
  def lighter : number -> t -> t
  def darker : number -> t -> t
  def updateLightness : (number -> number) -> t -> t
  def addWhite : number -> t -> t
  def subWhite : number -> t -> t
  def updateWhiteness : (number -> number) -> t -> t
  def addBlack : number -> t -> t
  def subBlack : number -> t -> t
  def updateBlackness : (number -> number) -> t -> t
  def setLuminance : number -> t -> t
  def blackAndWhite : t -> t

  // Inspecting color(s)
  def luminance : t -> number
  def perceivedLightness : t -> number
  def contrastRatio : t -> t -> number // since PR #1107

  // Alpha channel
  def alpha : t -> number
  def updateAlpha : (number -> number) -> t -> t
module end
```

## Types
```
  type t
```

The type `t` is the type of the colors. This modules supports four color spaces:
 - linear RGB: uses the primary colors red, green, and blue. The values for the three channels correspond to the physical intensity, and are normed to the interval between 0 and 1
 - SRGB: uses the same primary colors as linear RGB, but applies an encoding to the component values that roughly corresponds to a gamma correction of 2.2. This is mainly a compression feature so that fewer bits are needed to carry the same information as perceived by the human eye. The scale of SRGB roughly corresponds to how eyes perceive intensity, e.g. a value of 0.25 means that the pixel looks like one fourth of the maximum intensity although the physical brightness is lower than 0.25. The color system of the web bases on SRGB.
 - HSL: is a transformation of SRGB into hue (color tone), saturation (color intensity) and lightness.
 - HWB: is a transformation of SRGB into hue (color tone), white fraction, and black fraction.

All four color spaces support alpha channels.

All four color spaces are encoded with double precision numbers, i.e. colors are not limited to just 8 bits.

## Create colors from components
```
  def SRGB_unit : number -> number -> number -> t
  def SRGBA_unit : number -> number -> number -> number -> t
  def SRGB_8bit : number -> number -> number -> t
  def SRGBA_8bit : number -> number -> number -> number -> t
  def LinRGB : number -> number -> number -> t
  def LinRGBA : number -> number -> number -> number -> t
  def HSL : number -> number -> number -> t
  def HSLA : number -> number -> number -> number -> t
  def HWB : number -> number -> number -> t
  def HWBA : number -> number -> number -> number -> t
```
 - `SRGB_unit(r, g, b)` with values in the range 0..1
 - `SRGBA_unit(r, g, b, alpha)` with values in the range 0..1
 - `SRGB_8bit(r, g, b)` with values in the range 0..255
 - `SRGBA_8bit(r, g, b, alpha)` with values in the range 0..255
 - `LinRGB(r, g, b)` with values in the range 0..1
 - `LinRGBA(r, g, b, alpha)` with values in the range 0..1
 - `HSL(hue, sat, light)` where `hue` is in the range 0..360 and `sat` and `light` are in the range 0..1
 - `HSLA(hue, sat, light, alpha)` where `hue` is in the range 0..360 and `sat`, `light`, and `alpha` are in the range 0..1
 - `HWB(hue, white, black)` where `hue` is in the range 0..360 and `white` and `black` are in the range 0..1
 - `HSLA(hue, white, black, alpha)` where `hue` is in the range 0..360 and `white`, `black`, and `alpha` are in the range 0..1

## Import and export
```
  def importSRGB_unit : data -> t
  def importSRGB_8bit : data -> t
  def importLinRGB : data -> t
  def importHSL : data -> t
  def importHWB : data -> t
  def exportSRGB_unit : t -> { red:number, green:number, blue:number, alpha:number }
  def exportSRGB_8bit : t -> { red:number, green:number, blue:number, alpha:number }
  def exportLinRGB : t -> { red:number, green:number, blue:number, alpha:number }
  def exportHSL : t -> { hue:number, sat:number, light:number, alpha:number }
  def exportHWB : t -> { hue:number, white:number, black:number, alpha:number }
```

The `importXXX` functions take a record with the `red`, `green`, `blue`, `hue`, `sat`, `light`, `black`, `white`, and `alpha` fields as needed for the respective color space.

The `exportXXX` functions are the inverse of that, and return such a record. The export functions convert the color space if needed.

The SRGB functions ending in `_unit` take/deliver component values between 0 and 1 (the unit interval). The functions ending in `_8bit` take/deliver values between 0 and 255. The 8 bit values returned by exports are also rounded to integers.

## Conversion
```
  def toSRGB : t -> t
  def toLinRGB : t -> t
  def toHSL : t -> t
  def toHWB : t -> t
```
These functions convert the input (in any of the color spaces) to the desired color space.

## Parsing and printing
```
  def parseHex : string -> t
  def formatHex : t -> string
  def formatCSS : t -> string
```
 - `parseHex(s)` parses a hex string, e.g. "#45ab3f" and returns the color in SRGB format. The hex string must have 3, 4, 6, or 8 hex digits.
 - `formatHex(c)` prints the color as hex string (and if needed, it is first converted to SRGB). If the alpha value is 100%, the hex string will have 6 digits, and 8 otherwise.
 - `formatCSS(c)` prints the color as CSS function, e.g. `rgb(10% 20% 70%)`. This works for SRGB, HSL, and HWB directly. Linear RGB is first converted to SRGB.

## Mixing colors
```
  def add : t -> t -> t
  def sub : t -> t -> t
  def blend : t -> t -> number -> t
  def blendMany : array([t, number]) -> t
```

`add(c1, c2)` mixes the two colors additively. For example, by mixing red and blue you get magenta. The result will have the color space of `c1`, and the alpha value is also taken of `c1`.

`sub(c1, c2)` mixes the two colors subtractively. For example, mixing cyan and yellow results in green. The result will have the color space of `c1`, and the alpha value is also taken of `c1`.

`blend(c1, c2, p1)` blends the two colors, i.e. finds an average color in between. The number `p1` says (from 0 to 1) how much `c1` is in the result. For example, `blend(c1, c2, 0.5)` would mean that both colors are mixed in half. The result will have the color space of `c1`, and the alpha value is also taken of `c1`.

`blendMany(list)` blends several colors, e.g. `blendMany([c1, 1], [c2, 2], [c3, 1])` would mix 1/4 of `c1` into the result, and `2/4` of `c2`, and 1/4 of `c3`. The result will have the color space of the first color in the list, and also the alpha value of the first such color.

## Adjusting brightness and black/white tone
```
  def lighter : number -> t -> t
  def darker : number -> t -> t
  def updateLightness : (number -> number) -> t -> t
  def addWhite : number -> t -> t
  def subWhite : number -> t -> t
  def updateWhiteness : (number -> number) -> t -> t
  def addBlack : number -> t -> t
  def subBlack : number -> t -> t
  def updateBlackness : (number -> number) -> t -> t
  def luminance : t -> number
  def setLuminance : number -> t -> t
  def perceivedLightness : t -> number
  def blackAndWhite : t -> t
  def contrastRatio : t -> t -> number
```

The functions `lighter`, `darker` and `updateLightness` refer to the HSL color space, and change the `light` component. `lighter` adds a value, and `darker` substracts a value. With `updateLightness` the parameter function is called to change the lightness so that also more complex changes are possible. You can call these functions also for colors in other color spaces, and in this case the color is first converted to HSL before changing the lightness, and it is converted back to the original space afterwards.

The functions `addWhite`, `subWhite`, `addBlack`, `subBlack`, `updateWhiteness`, and `updateBlackness` refer to the HWB color space, and change the `white` or `black` component. A value is added to that component, or subtracted from it. The update functions use the parameter function to change white or black. You can call these functions also for colors in other color spaces, and in this case the color is first converted to HWB before changing the fraction of white or black, and it is converted back to the original space afterwards.

The function `luminance` returns an approximation of the brightness of the color, between 0 and 1 (the so-called relative luminance in the SRGB space). With `setLuminance` you can change the luminance of a color to match a given value.

The function `perceivedLightness` is another approximation of the brightness, between 0 and 100 (the so-called L* value). To my understanding it is close to the perceived brightness.

The function `blackAndWhite` returns the gray color (with black and white as extremes) that has the same luminance as the input color.

`contrastRatio` returns the [WCAG-defined](https://www.w3.org/TR/WCAG/#dfn-contrast-ratio) contrast ratio of two colors.

## Alpha channel
```
  def alpha : t -> number
  def updateAlpha : (number -> number) -> t -> t
```

`alpha(c)` returns the alpha value in the range 0 to 1.

`updateAlpha(f, c)` calls the function `f` to change the alpha value of the color.