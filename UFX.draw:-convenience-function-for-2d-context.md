# `UFX.draw`: convenience function for 2d context

## Quick usage example

    UFX.draw(context, "ss black fs rgb(0,0,200) ( m 0 100 l 100 -50 l -100 -50 ) f s")

## Overview

`UFX.draw` provides an alternate syntax for invoking the drawing methods of a canvas's 2d context. UFX does provide any wrapping or abstractions here, only an alternate syntax: the arguments passed to `UFX.draw` are converted directly into context methods.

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

## `UFX.draw` token list

Most common tokens have two forms: the full method name, or a 1- or 2-letter short form. All tokens are case-insensitive.

### Path tokens

| token | args | equivalent method call |
|:----------|:---------|:---------------------------|
| `beginpath` or `b` or `(` | 0 | `beginPath()` |
| `closepath` or `)` | 0 | `closePath()` |
| `moveto` or `m` | 2 | `moveTo(x, y)` |
| `lineto` or `l` | 2 | `lineTo(x, y)` |
| `quadraticcurveto` or `q` | 4 | `quadraticCurveTo(x0, y0, x1, y1)` |
| `beziercuverto` or `c` | 6 | `bezierCurveTo(x0, y0, x1, y1, x2, y2)` |
| `arc` or `a` | 5 | `arc(x, y, r, A0, A1, true)` |
| `antiarc` or `aa` | 5 | `arc(x, y, r, A0, A1, false)` |
| `arcto` | 5 | `arcTo(x1, y1, x2, y2, r)` |
| `o` or `circle` | 3 | `arc(x, y, r, 0, 2*Math.PI)` |
| `rr` or `roundedrect` | 5 | args are: `x`, `y`, `w`, `h`, `r` |

### Styling tokens

| token | args | equivalent method call |
|:----------|:---------|:---------------------------|
| `fs` or `fillstyle` | 1 | `fillStyle = s` |
| `ss` or `strokestyle` | 1 | `strokeStyle = s` |
| `lw` or `linewidth` | 1 | `lineWidth = w` |
| `lc` or `linecap` | 1 | `lineCap = s` |
| `al` or `alpha` or `globalalpha` | 1 | `globalAlpha = a` |
| `textalign` | 1 | `textAlign = s` |
| `textbaseline` | 1 | `textBaseline = s` |
| `tab` | 2 | `textAlign = a`<br>`textBaseline = b` |
| `shb` or `shadowblur` | 1 | `shadowBlur = s` |
| `shc` or `shadowcolor` | 1 | `shadowColor = s` |
| `shx` or `shadowx` or `shadowoffsetx` | 1 | `shadowOffsetX = x` |
| `shy` or `shadowy` or `shadowoffsety` | 1 | `shadowOffsetY = y` |
| `shxy` or `shadowxy` or `shadowoffsetxy` | 2 | `shadowOffsetX = x`<br>`shadowOffsetY = y` |
| `sh` or `shadow` | 4 | `shadowColor = c`<br>`shadowOffsetX = x`<br>`shadowOffsetY = y`<br>`shadowBlur = b` |
