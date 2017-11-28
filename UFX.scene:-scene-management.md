# `UFX.scene`: scene management #

A lightweight framework for managing a scene stack.

## Quick usage example ##

    UFX.scenes.play = {
        start: function () {
            // set up game here
            this.playing = true
        },
        think: function (dt) {
            // Update game state here
            if (!this.playing) UFX.scene.swap("gameover")
        },
        draw: function () {
            // Render game to screen here
        },
    }
    UFX.scenes.gameover = ...
    
    UFX.scene.init({ fps: 40 })
    UFX.scene.push("play")

## Overview ##

Scenes in UFX are the different modes that your game can be in. There's no strict rule for how you divide up different scenes, but generally it makes sense to divide it based on how input is handled. For instance, arrow keys might control the character in the gameplay scene, but move the cursor in the menu scene. (In some other game engines, scenes are called contexts, but of course "context" already means something in HTML5.)

Scenes are kept in a scene stack. You can push a scene onto the stack, or pop the top scene off the stack. Each frame the topmost scene's corresponding methods will be called. Certain methods are also invoked whenever the stack is modified. A stack is a common way to manage scenes, but if your scene logic is really simple, you can just treat it as a stack of size 1, which is the current scene.

There's no constructor for Scene objects. You just create an object with the appropriate methods. If you don't want to create a global variable for every Scene object, make them members of the object `UFX.scenes`. If you do this, you can also refer to them with the corresponding string. For example, `"play"` refers to `UFX.scenes.play`.

`UFX.scene` is also integrated with `UFX.playback` for recording gameplay. This is an advanced topic, covered in UFX Playbacks.

## function `UFX.scene.init`: register scene methods ##

This method requires the `UFX.ticker` module. It registers the appropriate methods with `UFX.ticker` so that they'll be called once per frame. You can optionally pass an options object argument. See `UFX.ticker.init` for valid options.

	UFX.scene.init({ fps: 40 })

## function `UFX.scene.top`: return the scene on top of the stack ##

	var scene = UFX.scene.top()

Returns `null` if the stack is currently empty.

## Stack methods examples

Examples to illustrate the method calls and stack changes when methods of `UFX.stack` are called. For each of these examples, imagine you start with three elements on the scene stack: `[A, B, C]`. Then `UFX.scene.top()` would return `C`, and `UFX.scene.top(1)` would return `B`.

`UFX.scene.push(D, x, y)` would call `C.suspend()`, add `D` to the stack, and call `D.start(x, y)`. This is the first row of the table.

Stack start state: `[A, B, C]`

| `UFX.scene` method | scene object methods | stack end state |
|:------------------:|:--------------------:|:---------------:|
| `push(D, x, y)` | `C.suspend()`<br>`D.start(x, y)` | `[A, B, C, D]` |
| `pop()` | `C.stop()`<br>`B.resume()` | `[A, B]` |
| `swap(D, x, y)` | `C.stop()`<br>`D.start(x, y)` | `[A, B, D]` |
| `flip()` | `C.suspend()`<br>`B.resume()` | `[A, C, B]` |
| `sink(2)` | `C.suspend()`<br>`B.resume()` | `[C, A, B]` |
| `raise(2)` | `C.suspend()`<br>`A.resume()` | `[B, C, A]` |

## functions `UFX.scene.push` and `UFX.scene.ipush`: add a scene to the stack ##

Push a scene onto the scene stack. The current scene on top of the stack (if it exists) has its `suspend` method called, if it exists. Then the new scene is pushed onto the stack and its `start` method is called, if it exists.

	UFX.scene.push(NextScene)

You have the option of storing your scenes in the object `UFX.scenes`. If you do this, you refer to a scene by its key when you call `UFX.scene.push`.

	UFX.scenes.next = NextScene
	UFX.scene.push("next")

If any additional arguments are passed to `UFX.scene.push`, they will be passed to the new scene's `start` method.

	UFX.scenes.action.start = function (level, difficulty) {
	   ...
	}
	UFX.scene.push("action", 3, "easy")

Calls to `UFX.scene.push` are not applied immediately. They will be applied at the next call to `UFX.scene.think`. This is usually what you want. But if you want the push to take effect immediately, use `UFX.scene.ipush`.

	UFX.scene.ipush(NextScene)

## functions `UFX.scene.pop` and `UFX.scene.ipop`: remove a scene from the stack ##

Pop a scene off the scene stack. The current scene's `stop` method is called, if it exists. Then it is removed from the top of the scene stack. If there's another scene on the stack, its `resume` method is called, if it exists.

	UFX.scene.pop()

Calls to `UFX.scene.pop` are not applied immediately. They will be applied at the next call to `UFX.scene.think`. This is usually what you want. But if you want the pop to take effect immediately, use `UFX.scene.ipop`.

	UFX.scene.ipop()

`UFX.scene.ipop` returns the scene that was popped off. `UFX.scene.pop` doesn't return anything.

## functions `UFX.scene.swap` and `UFX.scene.iswap`: replace the top scene ##

Replace the scene currently on top of the scene stack with another scene. The current scene's `stop` method is called, if it exists. The new scene's `start` method is then called, if it exists.

	UFX.scene.swap(NextScene)

You have the option of storing your scenes in the object `UFX.scenes`. If you do this, you refer to a scene by its key when you call `UFX.scene.swap`.

	UFX.scenes.next = NextScene
	UFX.scene.swap("next")

This is similar to a call to `UFX.scene.pop` followed by a call to `UFX.scene.push`. The only difference is that scene underneath the current scene does not have its `resume` and `suspend` methods called.

As with `UFX.scene.push`, if any additional arguments are passed to `UFX.scene.swap`, they will be passed to the new scene's `start` method.

Calls to `UFX.scene.swap` are not applied immediately. They will be applied at the next call to `UFX.scene.think`. This is usually what you want. But if you want the swap to take effect immediately, use `UFX.scene.iswap`.

	UFX.scene.iswap(NextScene)

## functions `UFX.scene.flip` and `UFX.scene.iflip`: swap the top two scenes ##

Swap the positions of the scene on top of the stack, and the scene immediately below it. The current scene's `suspend` method is called, if it exists. The new scene's `resume` method is then called, if it exists.

	UFX.scene.flip()

Calls to `UFX.scene.flip` are not applied immediately. They will be applied at the next call to `UFX.scene.think`. This is usually what you want. But if you want the swap to take effect immediately, use `UFX.scene.iflip`.

	UFX.scene.iflip()

## functions `UFX.scene.sink` and `UFX.scene.isink`: lower the top scene into the stack ##

Move the top scene down into the stack by a specified number of positions. The current scene's `suspend` method is called, if it exists. The new top scene's `resume` method is then called, if it exists.

	UFX.scene.sink(2)

There must currently be at least n + 1 elements of the scene stack, where n is the argument. Calls to `UFX.scene.sink` are not applied immediately. They will be applied at the next call to `UFX.scene.think`. This is usually what you want. But if you want the sink operation to take effect immediately, use `UFX.scene.isink`.

	UFX.scene.isink(2)

## functions `UFX.scene.raise` and `UFX.scene.iraise`: raise a scene to the top of the stack ##

Move a scene upwards in the stack by a specified number of places, so that it is now the top scene of the stack. The current scene's `suspend` method is called, if it exists. The new top scene's `resume` method is then called, if it exists.

	UFX.scene.raise(2)

There must currently be at least n + 1 elements of the scene stack, where n is the argument. Calls to `UFX.scene.flip` are not applied immediately. They will be applied at the next call to `UFX.scene.think`. This is usually what you want. But if you want the swap to take effect immediately, use `UFX.scene.iraise`.

	UFX.scene.iraise(2)

## function `UFX.scene.think`: update the current scene ##

The `think` method of the current scene will be called, if it exists. Any arguments passed to `UFX.scene.think` will be passed on to the scene's `think` method. If there are any queued stack updates, they will be resolved when this function is called, before calling `think` on the current scene.

	UFX.scene.think(dt)

If you used `UFX.scene.init` then you do not have to call this function manually. It will automatically be called once per update with the argument `dt`, the time in seconds since the last update. (For additional arguments, see `UFX.ticker`.)

## function `UFX.scene.draw`: render the current scene ##

The `draw` method of the current scene will be called, if it exists. Any arguments passed to `UFX.scene.draw` will be passed on to the scene's `draw` method.

	UFX.scene.draw()

If you used `UFX.scene.init` then you do not have to call this function manually. It will automatically be called once per frame. (For arguments, see `UFX.ticker`.)

## Scene objects ##

A scene is an object that gets pushed onto the scene stack. You can generally just define it as a collection of methods.

	var ActionScene = {
		start: function () {
		    // startup logic here
		},
		think: function (dt) {
		    // update game logic
		},
		draw: function () {
		    // draw the scene
		},
	}
	UFX.scene.push(ActionScene)

Generally you won't manually call any of the methods that are used by `UFX.scene`; they'll be called automatically. You can also of course define your own methods and members:

		draw: function () {
		    this.drawbackground()
		    this.drawsprites()
		},
		drawbackground: function () {
		    // ....
		},
		drawsprites: function () {
		    // ....
		},

The methods that are used by `UFX.scene` are: `startargs`, `start`, `thinkargs`, `think`, `draw`, `suspend`, `resume`, and `stop`. None of these are required. Any missing methods are simply skipped. With the exception of `startargs` and `thinkargs`, these methods should not return anything.

You can optionally define a scene as an element of the object `UFX.scenes`. This lets you refer to it by key name when pushing it onto the scene stack.

	UFX.scenes.action = {
		start: function () {
		    // startup logic here
		},
		think: function (dt) {
		    // update game logic
		},
		draw: function () {
		    // draw the scene
		},
	}
	UFX.scene.push("action")

### function `Scene.start`: begin scene ###

Called once when this scene is first added to the stack. This method can take any number of arguments, which are passed in via the call to `UFX.scene.push` or `UFX.scene.swap`.

### function `Scene.think`: update ###

Called for the scene on top of the stack whenever `UFX.scene.think` is called. This method can take any number of arguments, which are passed in via the call to `UFX.scene.think`. If you used `UFX.scene.init`, then this will be called once per update loop with three arguments (`dt`, `jframe`, `nframe`: see `UFX.ticker` for more details).

### function `Scene.draw`: render ###

Called for the scene on top of the stack whenever `UFX.scene.draw` is called. This method can take any number of arguments, which are passed in via the call to `UFX.scene.draw`. If you used `UFX.scene.init`, then this will be called once per frame with one argument (see `UFX.ticker` for more details).

### function `Scene.suspend`: suspend scene ###

Called when this scene remains on the stack, but is no longer the top element, e.g. when another scene is pushed onto the stack. Takes no arguments.

### function `Scene.resume`: resume scene ###

Called when this scene remain in the stack, and once again becomes the top element, e.g. when the scene on top of this one is popped off the stack. Takes no arguments.

### function `Scene.stop`: stop scene ###

Called when this scene is removed from the stack. Takes no arguments.

### function `Scene.startargs`: provide arguments for `Scene.start` ###

This method is for advanced use related to recording gameplay. Please see UFX Playbacks for more information.

### function `Scene.thinkargs`: provide arguments for `Scene.think` ###

This method is for advanced use related to recording gameplay. Please see UFX Playbacks for more information.

## constructor `UFX.SceneStack` ##

The object `UFX.scene` is an instance of `UFX.SceneStack`. If for some reason you want more than one scene stack, you can call `UFX.SceneStack` as a constructor.

	var myscenestack = UFX.SceneStack()
	myscenestack.init()
	myscenestack.push("menu")

All instances of `UFX.SceneStack` share the object `UFX.scenes`.