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

You may call `UFX.maximize` on the same element again if you want to update the options.

Whenever the window or screen is resized, `UFX.maximize` will resize the canvas accordingly. You can get the current canvas dimensions as normal via `canvas.width` and `canvas.height`.

## `UFX.maximize` options

### `fullscreen` (default: `false`)

If `fullscreen` is `false`, the canvas will be resized to fill the window. If it's `true`, the element will be fullscreened using [`canvas.requestFullscreen`](https://developer.mozilla.org/en-US/docs/Web/API/Element/requestFullscreen).

Web browsers place restrictions on when an element may be fullscreened. Generally the user needs to have already interacted with the page before fullscreening works. I recommend not setting `fullscreen` to `true` when you first load the page. Have it as an option that the user has to click on.

See `mustfullscreen` for how failures to fullscreen are handled.

### `stretch` (default: `true`)

The logical size of the canvas for drawing contexts (specified by `canvas.width` and `canvas.height`) is different from the actual displayed size of the canvas on the screen (specified by `canvas.style.width` and `canvas.style.height`). If `stretch` is `true`, then these will be the same. If `stretch` is set to `false`, the logical size of the canvas will not be changed, only the displayed size.

### `resize` (default: `true`)

If `resize` is `false`, then the canvas is not resized. Its logical size and display size both remain the same. It's just centered in the window (or screen), and the rest of the window (or screen) is filled with black.

### `aspects` (default: `[0]`)

A list of aspect ratios to consider. `UFX.maximize` will resize the canvas to one of the ratios in the list, whichever one is closer to the window's (or screen's) aspect ratio. A ratio can be expressed either as a regular number, such as `16/9`, or as a array of two numbers, such as `[16, 9]`.

    // Choose either landscape 16x9 or portrait 9x16, whichever is
    // closer to the window's aspect ratio.
    UFX.maximize(canvas, { aspects: [[16, 9], [9, 16]] })

The special value `0` indicates the canvas's original aspect ratio. The default value of `aspects` is `[0]`, meaning that the only ratio considered is the canvas's original ratio.

If you want to allow any aspect ratio, use the `free` option.

### `free` (default: `false`)

If `free` is `true`, then the canvas will be resized to fit the entire window (or screen). The `aspects` option will be ignored.

    UFX.maximize(canvas, { free: true })

### `exact` (default: `false`)

By default, the aspect ratio of the canvas after resizing does not have to be exactly equal to the specified ratio. Set `exact` to `true` to require the chosen dimensions to exactly match the given aspect ratio.

    // Consider only dimensions whose width:height ratio is exactly 16:9.
    UFX.maximize(canvas, { aspects: [[16, 9]], exact: true })

### `fillcolor` (default: `"black"`)

The color that gets filled in around the canvas, if it doesn't fill the entire window (or screen). Can be set to any CSS color string.

### `mustfullscreen` (default: `false`)

By default, if the fullscreen request fails, then `UFX.maximize` will fall back to filling the window instead. If you set the option `mustfullscreen` to `true`, then instead `UFX.maximize.stop()` will be called on a failure to fullscreen.

### `preventscroll` (default: `true`)

Prevent scrolling the webpage via touch events while the canvas is resized.

## Other methods

### `UFX.maximize.setoptions`

### `UFX.maximize.resetoptions`

### `UFX.maximize.isfullscreen`

### `UFX.maximize.stop`