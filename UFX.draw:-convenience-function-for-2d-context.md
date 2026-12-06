# `UFX.draw`: convenience function for 2d context

## Quick usage example

    UFX.draw(context, "ss black fs rgb(0,0,200) ( m 0 100 l 100 -50 l -100 -50 ) f s")

## Overview

`UFX.draw` provides an alternate syntax for invoking the drawing methods of CanvasRenderingContext2D associated with a canvas element. UFX does *not* provide any wrapping or abstractions here, only an alternate syntax: the arguments passed to `UFX.draw` are converted directly into context methods.

The quick usage example above is equivalent to the following series of calls:

    context.strokeStyle = "black"
    context.fillStyle = "rgb(0,0,200)"
    context.beginPath()
    context.moveTo(0, 100)
    context.lineTo(100, -50)
    context.lineTo(-100, -50)
    context.closePath()
    context.fill()
    context.stroke()

## function `UFX.draw`: invoke context methods

A call to UFX.draw will apply one or more methods on the specified context object. There are three ways to specify the context object:

1. Pass it as the first argument to `UFX.draw`.
1. Register it with `UFX.draw` by calling `UFX.draw.setcontext(context)`. After you do this, all calls to `UFX.draw` that don't get passed a context object will default to the registered context.
1. Extend the context by calling `UFX.draw.extend(context)` and then call it as a method on the context object itself: `context.draw(...)`

Each of these ways of specifying the context object will also work on other methods in the `UFX.draw` module, such as `UFX.draw.lingrad`. Here are examples of each of the three ways:

    // Draw to context1 by passing it as an argument
    UFX.draw(context1, "fr 0 0 100 100")
    UFX.draw(context1, "sr 0 0 100 100")

    // Draw to context2 by setting it to the default context
    UFX.draw.setcontext(context2)
    UFX.draw("fr 0 0 100 100")
    UFX.draw("sr 0 0 100 100")

    // Draw to context3 by extending it and calling its draw method
    UFX.draw.extend(context3)
    context3.draw("fr 0 0 100 100")
    context3.draw("sr 0 0 100 100")

Aside from the context, `UFX.draw` takes one or more additional arguments. These arguments contain tokens that tell `UFX.draw` which context methods to invoke, and the arguments for those methods. Arguments can be strings, numbers, or arrays (or in some cases gradient objects). Strings are treated as space-separated sequences of tokens. Arrays can contain strings, numbers, or other arrays. All strings are case-insensitive.

    var x = 50, y = 80, p = [x, y], color = "blue"

    // These are all equivalent
    UFX.draw(context, "ss blue b m 50 80 l 80 50 s")
    UFX.draw(context, "ss blue b m", x, y, "l", 80, 50, "s")
    UFX.draw(context, "ss", color, "b m", p, "l 80 50", "s")
    UFX.draw(context, "ss blue b", ["m 50", 80, "l"], y, [x, "s"])
    UFX.draw(context, [["ss", "blue"], ["b"], ["m", p], ["l", 80, 50], ["s"]])

Most arguments will be strings and numbers, as in this example. One exception is the `fs` and `ss` tokens, to which you can pass any object that can be assigned to `context.fillStyle` and `context.strokeStyle`, such as gradient objects.

The syntax for the string argument is loosely based on the specification for SVG paths, but it's not identical to it. To improve parsing efficiency, spaces are not optional: `"(l0 100)f"` is not a valid replacement for `"( l 0 100 ) f"`. Arguments that could normally be written with spaces must be written without spaces when passed to UFX.draw: `"fs rgb(0, 0, 100)"` is not a valid replacement for `"fs rgb(0,0,100)"`.

Each token is followed by a certain number of arguments. Arguments are never optional, and each token must be followed by the exact number of arguments it expects.

Since `UFX.draw` calls are translated directly into context methods, you can mix them together freely:

    UFX.draw(context, "ss black fs rgb(0,0,200) (")
    context.moveTo(0, 100)
    UFX.draw(context, "l 100 -50 l -100 -50")
    context.closePath()
    context.fill()
    UFX.draw("s")

## `UFX.draw` token overview

Most common tokens have two forms: the full method name, or a 1- or 2-letter short form. All tokens are case-insensitive.

## `UFX.draw` token reference

Refer to [the API reference](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D#reference) for more information on these methods.

### Drawing rectangles

| token | args | equivalent method call |
|:----------|:---------|:---------------------------|
| `cr` or `clearrect` | 4 | `clearRect(x, y, w, h)` |
| `fr` or `fillrect` | 4 | `fillRect(x, y, w, h)` |
| `sr` or `strokerect` | 4 | `strokeRect(x, y, w, h)` |
| `fsr` or `fillstrokerect` | 4 | `fillRect(x, y, w, h)`<br>`strokeRect(x, y, w, h)` |
| `sfr` or `strokefillrect` | 4 | `strokeRect(x, y, w, h)`<br>`fillRect(x, y, w, h)` |
| `c0` or `clearall` | 0 | `clearRect(0, 0, canvas.width, canvas.height)` |
| `f0` or `fillall` | 0 | `fillRect(0, 0, canvas.width, canvas.height)` |

Note that `clearall` and `fillall` may not work as intended if the state has any transformations. Consider `reset` in that case.

### Drawing text

| token | args | equivalent method call |
|:----------|:---------|:---------------------------|
| `ft` or `filltext` | 3 | `fillText(text, x, y)` |
| `ft0` or `filltext0` | 1 | `fillText(text, 0, 0)` |
| `st` or `stroketext` | 3 | `strokeText(text, x, y)` |
| `st0` or `stroketext0` | 1 | `strokeText(text, 0, 0)` |
| `fst` or `fillstroketext` | 3 | `fillText(text, x, y)`<br>`strokeText(text, x, y)` |
| `fst0` or `fillstroketext0` | 1 | `fillText(text, 0, 0)`<br>`strokeText(text, 0, 0)` |
| `sft` or `strokefilltext` | 3 | `strokeText(text, x, y)`<br>`fillText(text, x, y)` |
| `sft0` or `strokefilltext0` | 1 | `strokeText(text, 0, 0)`<br>`fillText(text, 0, 0)` |

Note that you **cannot** put spaces in token arguments, even inside quotes. So for instance, the following will fail:

    UFX.draw(context, "ft 'Hello World!' 200 100")

Because text often needs to have spaces, for `text` arguments, tildes (`~`) will be replaced with spaces before applying:

    UFX.draw(context, "ft Hello~world! 200 100")  // equivalent to context.fillText("Hello world!", 200, 100)

`UFX.draw` does not provide a way to draw text with tildes. Just use `context.fillText` or the equivalent.

### Line styles

| token | args | equivalent method call |
|:----------|:---------|:---------------------------|
| `lw` or `linewidth` | 1 | `lineWidth = w` |
| `lc` or `linecap` | 1 | `lineCap = s` |
| `lj` or `linejoin` | 1 | `lineJoin = s` |
| `miterlimit` | 1 | `miterLimit = x` |
| `linedash` | 1 | see below |
| `linedashoffset` | 1 | `lineDashOffset = x` |

The `linedash` token takes a single string argument which is parsed as a comma-separated sequence of numbers and passed as an Array to `setLineDash`. The following are equivalent:

    UFX.draw(context, "linedash 1,2,3")
    context.setLineDash([1, 2, 3])

You cannot pass an Array directly. This will fail:

    UFX.draw(context, "linedash", [1,2,3])  // Incorrect

### Text styles

| token | args | equivalent method call |
|:----------|:---------|:---------------------------|
| `font` | 1 | `font = f` |
| `ta` or `textalign` | 1 | `textAlign = s` |
| `tb` or `textbaseline` | 1 | `textBaseline = s` |
| `tab` or `textalignbaseline` | 2 | `textAlign = a`<br>`textBaseline = b` |
| `direction` | 1 | `direction = s` |
| `letterspacing` | 1 | `letterSpacing = s` |
| `fontkerning` | 1 | `fontKerning = s` |
| `fontstretch` | 1 | `fontStretch = s` |
| `fontvariantcaps` | 1 | `fontVariantCaps = s` |
| `textrendering` | 1 | `textRendering = s` |
| `wordspacing` | 1 | `wordSpacing = s` |
| `lang` | 1 | `lang = s` |

### Fill and stroke styles

| token | args | equivalent method call |
|:----------|:---------|:---------------------------|
| `fs` or `fillstyle` | 1 | `fillStyle = s` |
| `ss` or `strokestyle` | 1 | `strokeStyle = s` |

### Shadows

| token | args | equivalent method call |
|:----------|:---------|:---------------------------|
| `shb` or `shadowblur` | 1 | `shadowBlur = s` |
| `shc` or `shadowcolor` | 1 | `shadowColor = s` |
| `shx` or `shadowx` or `shadowoffsetx` | 1 | `shadowOffsetX = x` |
| `shy` or `shadowy` or `shadowoffsety` | 1 | `shadowOffsetY = y` |
| `shxy` or `shadowxy` or `shadowoffsetxy` | 2 | `shadowOffsetX = x`<br>`shadowOffsetY = y` |
| `sh` or `shadow` | 4 | `shadowColor = c`<br>`shadowOffsetX = x`<br>`shadowOffsetY = y`<br>`shadowBlur = b` |

### Paths

| token | args | equivalent method call |
|:----------|:---------|:---------------------------|
| `beginpath` or `b` or `(` | 0 | `beginPath()` |
| `closepath` or `)` | 0 | `closePath()` |
| `moveto` or `m` | 2 | `moveTo(x, y)` |
| `lineto` or `l` | 2 | `lineTo(x, y)` |
| `beziercuverto` or `c` | 6 | `bezierCurveTo(x0, y0, x1, y1, x2, y2)` |
| `quadraticcurveto` or `q` | 4 | `quadraticCurveTo(x0, y0, x1, y1)` |
| `arc` or `a` | 5 | `arc(x, y, r, A0, A1, true)` |
| `antiarc` or `aa` | 5 | `arc(x, y, r, A0, A1, false)` |
| `arcto` | 5 | `arcTo(x1, y1, x2, y2, r)` |
| `o` or `circle` | 3 | `arc(x, y, r, 0, 2*Math.PI)` |
| `ellipse` | 7 | `ellipse(x, y, rx, ry, rot, A0, A1)` |
| `aellipse` or `antiellipse` | 7 | `ellipse(x, y, rx, ry, rot, A0, A1, true)` |
| `rect` | 4 | `rect(x, y, w, h)` |
| `roundrect` | 5 | `roundRect(x, y, w, h, r)` |

[The `roundRect` method](https://developer.mozilla.org/en-US/docs/Web/API/CanvasRenderingContext2D/roundRect) allows for more complicated forms of the radius arg. These are not supported by UFX.draw.

### Drawing paths

| token | args | equivalent method call |
|:----------|:---------|:---------------------------|
| `f` or `fill` | 0 | `fill()` |
| `s` or `stroke` | 0 | `stroke()` |
| `clip` | 0 | `clip()` |

### Transformations

| token | args | equivalent method call |
|:----------|:---------|:---------------------------|
| `r` or `rotate` | 1 | `rotate(A)` |
| `z` or `scale` | 2 | `scale(sx, sy)` |
| `zx` or `xscale` | 1 | `scale(sx, 1)` |
| `zy` or `yscale` | 1 | `scale(1, sy)` |
| `z2` or `scale2` | 1 | `scale(s, s)` |
| `hflip` | 0 | `scale(-1, 1)` |
| `vflip` | 0 | `scale(1, -1)` |
| `t` or `translate` | 2 | `translate(dx, dy)` |
| `x` or `transform` | 6 | `transform(m11, m12, m21, m22, dx, dy)` |
| `settransform` | 6 | `setTransform(m11, m12, m21, m22, dx, dy)` |
| `xshear` | 1 | `transform(1, 0, m21, 1, 0, 0)` |
| `yshear` | 1 | `transform(1, m12, 0, 1, 0, 0)` |

### Compositing

| token | args | equivalent method call |
|:----------|:---------|:---------------------------|
| `al` or `alpha` or `globalalpha` | 1 | `globalAlpha = a` |
| `gco` or `globalcompositeoperation` | 1 | `globalCompositeOperation = s` |

### Drawing images

| token | args | equivalent method call |
|:----------|:---------|:---------------------------|
| `drawimage` | 3 | `drawImage(img, x, y)` |
| `drawimage0` | 1 | `drawImage(img, 0, 0)` |
| `drawsubimage` | 9 | `drawImage(img, sx, sy, sw, sh, dx, dy, dw, dh)` |

The `img` argument is a CanvasImageSource object.

### Image smoothing

| token | args | equivalent method call |
|:----------|:---------|:---------------------------|
| `enableimagesmoothing` | 0 | `imageSmoothingEnabled = true` |
| `disableimagesmoothing` | 0 | `imageSmoothingEnabled = false` |
| `imagesmoothingquality` | 1 | `imageSmoothingQuality = s` |

### The canvas state

| token | args | equivalent method call |
|:----------|:---------|:---------------------------|
| `[` or `save` | 0 | `save()` |
| `]` or `restore` | 0 | `restore()` |
| `reset` | 0 | `reset()` |

### Filters

| token | args | equivalent method call |
|:----------|:---------|:---------------------------|
| `filter` | 1 | `filter = s` |

## function `UFX.draw.text`: draw text

This is a convenience function to execute some drawing commands related to text. It also handles
word wrap.

	UFX.draw.text(context, "Hello world", [100, 100], 32, "sans-serif", { bold: true })

The first argument, the drawing context, can be automatically specified the same way it is with
`UFX.draw`. The next four arguments are required: the text to draw, the position, the font size in
pixels, and the font name. You may optionally give another argument to specify additional options.

The recognized keys for the optional argument are:

* `width`: maximum width for word wrap, in pixels. If not specified, then no width is imposed. In
  any event, the text is always wrapped at `"\n"` characters.
* `lineheight`: factor by which to space lines vertically, in units of the font size. Defaults to
  `1`.
* `fill`: fill style. Set to `null` for no fill. If not specified, uses whatever the context `fill`
  property is currently set to.
* `stroke`: stroke style. If not specified, but `owidth` is specified, uses whatever the context
  `stroke` property is currently set to.
* `owidth`: outline width, in units of outline units. 1 outline unit is 1/12 the font size, chosen
  so that `owidth = 1` is a good default. Defaults to `1` if `stroke` is specified.
* `shadow`: a length-4 Array to specify the shadow parameters, e.g. `["black", 1, 2, 1]`. The
  elements are, in order, shadow color, shadow x-offset, shadow y-offset, and shadow blur. The units
  are shadow units. 1 shadow unit is 1/18 the font size, chosen so that 1 is roughly a good value.
  If not specified, no shadow will be drawn.
* `shade`: if set, a horizontal gradient will be applied over the text, with lighter color at top
  and darker at bottom. 1 is a good default value. Negative values can be used to put the lighter
  color at bottom.
* `bold`: a string for the font weight, e.g. `"bolder"` or `"200"`. If set to `true`, then this is
  equivalent to `"bold"`.
* `italic`: a string for the font style, e.g. `"italic"`. If set to `true`, then this is equivalent
  to `"italic"`.
* `align`: a string for the text align, e.g. `"center"`. If not specified, then uses whatever the
  context `textAlign` property is currently set to.
* `baseline`: a string for the text baseline, e.g. `"middle"`. If not specified, then uses whatever
  the context `textBaseline` property is currently set to.
* `tab`: shorthand for `align` and `baseline`, e.g. `"center middle"`.
* `angle`: clockwise rotation angle in radians. Defaults to `0`.

Not supported (but could be): `font-variant`, `line-join`, `line-cap`, `miter-limit`, `globalAlpha`.

## function `UFX.draw.lingrad`: create a linear gradient

This is a shorthand for calling `context.createLinearGradient`, followed by any number of calls to `gradient.addColorStop`. It takes at least 4 arguments.

    var grad = UFX.draw.lingrad(context, 0, 0, 300, 150, 0, "red", 0.5, "blue", 1, "rgba(0,0,255,0.5)")

is equivalent to:

    var grad = context.createLinearGradient(0, 0, 300, 150)
    grad.addColorStop(0, "red")
    grad.addColorStop(0.5, "blue")
    grad.addColorStop(1, "rgba(0,0,255,0.5)")

The context on which `createLinearGradient` is called can be specified in any of the 3 ways that it can be specified for `UFX.draw`. However, this function does not support array arguments or space-separated-string arguments like `UFX.draw` does.

## function `UFX.draw.radgrad`: create a radial gradient

This is a shorthand for calling `context.createRadialGradient`, followed by any number of calls to `gradient.addColorStop`. It takes at least 6 arguments.

    var grad = UFX.draw.radgrad(context, 0, 0, 0, 300, 0, 500, "red", 0.5, "blue", 1, "rgba(0,0,255,0.5)")

is equivalent to:

    var grad = context.createRadialGradient(0, 0, 0, 300, 0, 500)
    grad.addColorStop(0, "red")
    grad.addColorStop(0.5, "blue")
    grad.addColorStop(1, "rgba(0,0,255,0.5)")

The context on which `createRadialGradient` is called can be specified in any of the 3 ways that it can be specified for `UFX.draw`. However, this function does not support array arguments or space-separated-string arguments like `UFX.draw` does.