# Quick usage example

    UFX.key.init()
    UFX.key.remap({"space": "jump"})
    let kstate = UFX.key.state()
    if (kstate.down.jump) handle_jump()

# Overview

Call `UFX.key.init()` once to start capturing keyboard events. Thereafter call `UFX.key.state()` once a frame. This returns a JSONable object representing all key event since the last frame, as well as the current state of any keys being held down.

    let kstate = UFX.key.state()
    kstate.down[keyname]  // truthy if the given key was pressed since the last frame
    kstate.up[keyname]  // truthy if the given key was released since the last frame
    kstate.ispressed[keyname]  // truthy if the given key is currently being held down

The variable `UFX.key.ispressed` is also available at any time and is equal to what `kstate.ispressed` would be if you called `UFX.key.state()` right now.

    UFX.key.ispressed[keyname]  // truthy if the given key is currently being held down

To minimize JSON representation, falsy values are typically `undefined` and truthy values are typically `1`.

# Key names

The variable `UFX.key.map` maps from key codes to the names given to keys by this module.

    UFX.key.map = {
        8: "backspace", 9: "tab", 13: "enter", 16: "shift", 17: "ctrl", 18: "alt", 20: "caps",
        27: "esc", 32: "space", 33: "pgup", 34: "pgdn", 35: "end", 36: "home",
        37: "left", 38: "up", 39: "right", 40: "down", 45: "ins", 46: "del",
        48: "0", 49: "1", 50: "2", 51: "3", 52: "4", 53: "5", 54: "6", 55: "7", 56: "8", 57: "9",
        59: "semicolon", 61: "equals",
        65: "A", 66: "B", 67: "C", 68: "D", 69: "E", 70: "F", 71: "G", 72: "H", 73: "I", 74: "J",
        75: "K", 76: "L", 77: "M", 78: "N", 79: "O", 80: "P", 81: "Q", 82: "R", 83: "S", 84: "T",
        85: "U", 86: "V", 87: "W", 88: "X", 89: "Y", 90: "Z",
        96: "np0", 97: "np1", 98: "np2", 99: "np3", 100: "np4",
        101: "np5", 102: "np6", 103: "np7", 104: "np8", 105: "np9",
        106: "star", 107: "plus", 109: "hyphen", 110: "period", 111: "slash",
        112: "F1", 113: "F2", 114: "F3", 115: "F4", 116: "F5", 117: "F6",
        118: "F7", 119: "F8", 120: "F9", 121: "F10", 122: "F11", 123: "F12",
        144: "num", 188: "comma", 190: "period", 
        191: "slash", 192: "backtick",
        219: "openbracket", 220: "backslash", 221: "closebracket", 222: "apostrophe",
    }

## Overwriting key names

You can overwrite the values of `UFX.key.map` and it'll work.

    UFX.key.map[13] = "ret"  // defaults to "enter"
    UFX.key.init()
    UFX.key.pressed.ret  // Whether Enter is currently pressed.

However a better alternative is to call `UFX.key.remap` with a map from the above name to the name you want. This will then let you refer to that key by your preferred name.

    UFX.key.remap({ enter: "ret" })
    UFX.key.init()
    UFX.key.pressed.ret  // Whether Enter is currently pressed.

You can also map multiple keys to the same value.

    UFX.key.remap({ enter: "jump", space: "jump" })
    UFX.key.init()
    UFX.key.pressed.jump  // Whether either Enter or Space is currently pressed.

You can map key names to other key names.

    UFX.key.remap({ enter: "space" })
    UFX.key.init()
    UFX.key.pressed.space  // Whether either Enter or Space is currently pressed.


