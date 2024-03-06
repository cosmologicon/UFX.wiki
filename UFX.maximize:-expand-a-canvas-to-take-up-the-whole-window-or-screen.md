# UFX.maximize: expand a canvas to take up the whole window or screen

## Quick usage example

    let canvas = document.createElement("canvas")
    document.body.appendChild(canvas)
    canvas.width = 1920
    canvas.height = 1080
    UFX.maximize(canvas)

## `UFX.maximize`

Call `UFX.maximize` to have a single HTML element (typically a canvas) take up the entire window or screen. If no options are specified, the canvas will be resized to the maximum possible dimensions that fit in the window while maintaining the same aspect ratio as before the call to `UFX.maximize`, and the area outside the canvas will be black. Options are specified with an optional second argument:

    UFX.maximize(canvas, { fullscreen: true, fillcolor: "gray" })

Whenever the window or screen is resized, `UFX.maximize` will resize the canvas accordingly.

## `UFX.maximize` options

### `fullscreen`

If `fullscreen` is `false` (the default), the canvas will be resized to fill the window. If it's `true`, the element will be fullscreened using [`canvas.requestFullscreen`](https://developer.mozilla.org/en-US/docs/Web/API/Element/requestFullscreen).

Web browsers place restrictions on when an element may be fullscreened. See `mustfullscreen` for how to handle failures.

### `stretch`

The logical size of the canvas for drawing contexts (specified by `canvas.width` and `canvas.height`) is different from the actual displayed size of the canvas on the screen (specified by `canvas.style.width` and `canvas.style.height`). If `stretch` is `true` (the default), then these will be the same.

### `resize`

### `aspects`

### `aspect0`

### `exact`

### `free`

### `preventscroll`

### `fillcolor`

### `mustfullscreen`

By default, if the fullscreen request fails, then `UFX.maximize` will fall back to filling the window instead. If you set the option `mustfullscreen` to `true`, then instead `UFX.maximize.stop()` will be called on a failure to fullscreen.

## Other methods

### `UFX.maximize.setoptions`

### `UFX.maximize.resetoptions`

### `UFX.maximize.isfullscreen`

### `UFX.maximize.stop`