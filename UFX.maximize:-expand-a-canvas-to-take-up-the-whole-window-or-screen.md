# UFX.maximize: expand a canvas to take up the whole window or screen

## Quick usage example

    let canvas = document.createElement("canvas")
    document.body.appendChild(canvas)
    canvas.width = 1920
    canvas.height = 1080
    UFX.maximize(canvas)

## `UFX.maximize`

Call `UFX.maximize` to have a single HTML DOM element take up the entire window or screen. This can be any element with the `width` and `height` properties, but it's typically a canvas. If no options are specified, the canvas will be resized to the maximum possible dimensions that fit in the window while maintaining the same aspect ratio as before the call to `UFX.maximize`, and the area outside the canvas will be black. Options are specified with an optional second argument:

    UFX.maximize(canvas, { fullscreen: true, fillcolor: "gray" })

Thereafter, whenever the window or screen is resized, `UFX.maximize` will resize the canvas accordingly. You can get the current canvas dimensions as normal via `canvas.width` and `canvas.height`.

## `UFX.maximize` options

Pass any options as the second argument to `UFX.maximize`. It's fine to call `UFX.maximize` on the same canvas multiple times, so if you want to update the options at any point, just call it on the same canvas again.

    UFX.maximize(canvas, { fillcolor: "gray" })
    ...
    UFX.maximize(canvas, { fullscreen: true })

The options persist if you don't specify them. In the above example, the `fillcolor` option would still be `"gray"` after the second call. See also `UFX.maximize.setoptions` and `UFX.maximize.resetoptions` below.

### `fullscreen` (default: `false`)

If `fullscreen` is `false`, the canvas will be resized to fill the window. If it's `true`, the element will be fullscreened using [`canvas.requestFullscreen`](https://developer.mozilla.org/en-US/docs/Web/API/Element/requestFullscreen).

Web browsers place restrictions on when an element may be fullscreened. Generally the user needs to have already interacted with the page before fullscreening works. I recommend not setting `fullscreen` to `true` when you first load the page. Have it as an option that the user has to click on.

Even if it's allowed, the browser typically allows the user to leave fullscreen mode. So setting this does not guarantee that the canvas actually remains fullscreened. See `UFX.maximize.isfullscreen` to test whether the canvas is actually fullscreened. See `mustfullscreen` for how failures to fullscreen are handled.

### `resize` (default: `true`)

Whether to change the logical size of the canvas.

The logical size of the canvas for drawing contexts (specified by `canvas.width` and `canvas.height`) is different from the actual displayed size of the canvas on the screen (specified by `canvas.style.width` and `canvas.style.height`). If `resize` is `true`, then these will be the same. If `resize` is set to `false`, the logical size of the canvas will remain its original size (i.e. `canvas.width` and `canvas.height` will not change), while the displayed size will be chosen based on the other arguments. The logical size and display size may have different aspect ratios, depending on the arguments.

Known issue: in fullscreen mode, `resize = false` along with `stretch = true` does not behave as expected.

### `stretch` (default: `true`)

Whether to change the display size of the canvas.

If both `resize` and `stretch` are `false`, then the canvas is not resized at all. Its logical size and display size both remain the same. It's just centered in the window (or screen), and the rest of the window (or screen) is filled with black. This argument is ignored if `resize` is `true`.

### `aspects` (default: `[0]`)

A list of aspect ratios to consider. `UFX.maximize` will resize the canvas to one of the ratios in the list, whichever one is closer to the window's (or screen's) aspect ratio. A ratio can be expressed either as a regular number, such as `16/9`, or as a array of two numbers, such as `[16, 9]`.

    // Choose either landscape 16x9 or portrait 9x16, whichever is
    // closer to the window's aspect ratio.
    UFX.maximize(canvas, { aspects: [[16, 9], [9, 16]] })

The special value `0` indicates the canvas's original aspect ratio. The default value of `aspects` is `[0]`, meaning that the only ratio considered is the canvas's original ratio.

As a shorthand, if there's just one aspect ratio to consider, you can use the `aspect` option:

    // Equivalent to { aspects: [1.4] }
    UFX.maximize(canvas, { aspect: 1.4 })

If you want to allow any aspect ratio, use the `free` option.

### `free` (default: `false`)

If `free` is `true`, then the canvas will be resized to fit the entire window (or screen). The `aspects` option will be ignored.

    UFX.maximize(canvas, { free: true })

### `exact` (default: `false`)

By default, the aspect ratio of the canvas after resizing does not have to be exactly equal to the specified ratio: the dimensions can be rounded to the nearest pixel. Set `exact` to `true` to require the chosen dimensions to exactly match the given aspect ratio.

    // Consider only dimensions whose width:height ratio is exactly 16:9.
    canvas.width = 1600
    canvas.height = 900
    UFX.maximize(canvas, { exact: true })

If you use this option you must specify aspect ratios as pairs of integers. If you specify a ratio as a single number the `exact` option will be ignored.

    UFX.maximize(canvas, { aspect: 16/9, exact: true })  // No: exact is ignored.
    UFX.maximize(canvas, { aspect: [16, 9], exact: true })  // Yes.

### `fillcolor` (default: `"black"`)

The color that gets filled in around the canvas, if it doesn't fill the entire window (or screen). Can be set to any CSS color string.

### `mustfullscreen` (default: `false`)

By default, if the fullscreen request fails, or the user manually exits fullscreen mode, then `UFX.maximize` will fall back to filling the window instead. If you set the option `mustfullscreen` to `true`, then instead `UFX.maximize.stop()` will be called on a failure to fullscreen.

### `preventscroll` (default: `true`)

Prevent scrolling the webpage via touch events while the canvas is maximized.

## Other methods

### `UFX.maximize.setoptions`

An alternative way to set options. Takes one argument, equivalent to the second argument to `UFX.maximize`. If you've already called `UFX.maximize` on a canvas, then this is equivalent to calling it again on the same element. These two methods are equivalent:

    // Method 1
    UFX.maximize(canvas, args1)
    ...
    UFX.maximize(canvas, args2)

    // Method 2
    UFX.maximize(canvas, args1)
    ...
    UFX.setoptions(args2)

You can also call `UFX.maximize.setoptions` before calling `UFX.maximize`, to set the options before you have the canvas element. Nothing will actually happen until you call `UFX.maximize`.

### `UFX.maximize.resetoptions`

Reset all options to their default values.

    UFX.maximize.resetoptions()

You can optionally pass in arguments if you don't want them set to the defaults.

    // Reset all options to their default values, except set `fullscreen` to `true`.
    UFX.maximize.resetoptions({ fullscreen: true })

### `UFX.maximize.isfullscreen`

Returns a boolean, indicating whether the canvas is actually fullscreened.

    if (UFX.maximize.isfullscreen()) { ...

### `UFX.maximize.size`

An object containing the following fields:

* `UFX.maximize.size.L`: 2-element Array of the canvas logical size, equal to `[canvas.width, canvas.height]`.
* `UFX.maximize.size.D`: 2-element Array of the canvas display size, given by `canvas.style.width` and `canvas.style.height`.
* `UFX.maximize.size.A`: the aspect ratio chosen. This will either be a single value, or a 2-element Array. If `free` is `true`, then this has the special value -1. If the aspect ratio is given as 0, or no aspect ratio is given, then this will be the canvas's original size.

### `UFX.maximize.scale`

An object containing scale factors between the canvas logical size (`L`), display size (`D`), and aspect ratio (`A`). Each is a 2-element Array with x ratios and y ratios. For example, if `UFX.maximize.size.L` is [333, 444], and `UFX.maximize.size.D` is [555, 666], then `UFX.maximize.scale.LD` is [333/555, 444/666].

If `UFX.maximize.size.A` is a single value, then the corresponding fields (e.g. `UFX.maximize.scale.LA`) is `null`.

Typically the two elements of each Array are close but not exactly equal to each other (unless `exact` is set to `true`). However if `resize` is `false` then they can be very different.

### `UFX.maximize.stop`

Restore the canvas to its state from before `UFX.maximize` was called.

    UFX.maximize.stop()

`UFX.maximize.stop` will restore the canvas's CSS styles and dimensions from before the call to `UFX.maximize` was made.