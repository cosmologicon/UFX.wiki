# Quick usage example

    let pointer = UFX.pointer(document.body)
    if (pointer.click) handle_click_at(pointer.pos)

# Overview

Call `UFX.pointer` once a frame, passing in an HTML DOM element, such as `document.body` or a canvas. `UFX.pointer` will capture mouse and touch events on the given element, and return an object that represents the events since the previous frame (or since the last time `UFX.pointer` was called).

`UFX.pointer` is not appropriate for very complex UI designs. It does not try to report all events with 100% accuracy. Certain edge cases will be dropped, such as right-clicking while the left mouse button is held down, or tapping while another finger is held down.

Left mouse button and single-finger touch events are merged into the non-prefixed names (such as `pointer.click`). Middle-button (e.g. `pointer.mclick`), right-button (e.g. `pointer.rclick`), and two-finger (e.g. `pointer.dclick`) events are also reported with the `m`, `r`, and `d` prefixes. Vertical scroll wheel and pinch events are also returned.

# Return value fields

I recommend assigning the return value of `UFX.pointer` to an object. I'll call it `pointer` for this section.

    let pointer = UFX.pointer(canvas)

## `pointer.pos`

## `pointer.within`

## `pointer.click` (`pointer.mclick`, `pointer.rclick`, `pointer.dclick`)

## `pointer.down` (`pointer.mdown`, `pointer.rdown`, `pointer.ddown`)

## `pointer.up` (`pointer.mup`, `pointer.rup`, `pointer.dup`)

## `pointer.drag` (`pointer.mdrag`, `pointer.rdrag`, `pointer.ddrag`)

## `pointer.move` (`pointer.mmove`, `pointer.rmove`, `pointer.dmove`)

## `pointer.hold` (`pointer.mhold`, `pointer.rhold`, `pointer.dhold`)

## `pointer.cancel` (`pointer.mcancel`, `pointer.rcancel`, `pointer.dcancel`)

## `pointer.current`

## `pointer.wheel`

## `pointer.pinch`

# `UFX.pointer` options

## `UFX.pointer.roundpos` (default: `true`)

## `UFX.pointer.allowcontextmenu` (default: `false`)

## `UFX.pointer.thold` (default: `0.5`)

## `UFX.pointer.rhold` (default: `5`)

## `UFX.pointer.spinch` (default: `0`)

## `UFX.pointer.lpinch` (default: `0.25`)

## `UFX.pointer.atilt` (default: `10`)

# Other attributes

## `UFX.pointer.touch`

## `UFX.pointer.pos`

## `UFX.pointer.within`

