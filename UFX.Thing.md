A simple entity/component system for managing game entities.

## Quick usage example

    var HasHealthPointsComponent = {
        init: function (health) {
            this.health = health
        },
        takedamage: function (damage) {
            this.health -= damage
        },
    }
    var MakesNoiseComponent = {
        jump: function () {
            playsound("boing")
        },
        takedamage: function () {
            playsound("ouch")
        },
    }

    var player = UFX.Thing()
        .addcomp(HasHealthPointsComponent, 100)
        .addcomp(MakesNoise)
    player.takedamage(10)

## Overview

`UFX.Thing` implements a simple variation of a component-based entity system. This is an alternative to a class hierarchy that encourages code reuse and comprehensible code structure. For more information, especially if you are unfamiliar with component-based systems, please see UFX.Thing usage.

To use, call `UFX.Thing()` to construct an entity, and add one or more components to it using `addcomp`.

A component in UFX is an objects with one or more methods. A component itself cannot have any members, and `this` within the methods always refers to the entity. When an entity's method is invoked, it invokes the method of every component with a method by that name.

## Method modes

Each method of an entity has a mode, which determines how arguments are passed to the component methods, and how the return values of the methods are used.

Suppose an entity `entity` has two components `comp1` and `comp2`, which both define a method `f`. When `entity.f(x)` is called, here's what happens, for different values of the mode of `entity.f`:

* `null` (the default): Call `comp1.f(x)`. Call `comp2.f(x)` and return its return value.
* `"some"`: Call `comp1.f(x)`. If its return value is truthy, return it. If its return value is falsy, call `comp2.f(x)` and return its return value.
* `"every"`: Call `comp1.f(x)`. If its return value if falsy, return it. If its return value is truthy, call `comp2.f(x)` and return its return value.
* `"getarray"`: Return `[comp1.f(x), comp2.f(x)]`.
* `"putarray"`: Return `[comp1.f(x[0]), comp2.f(x[1])]`. `x` must be an `Array`.
* `"sum"`: Return `comp1.f(x) + comp2.f(x)`.
* `"min"`: Return `Math.min(comp1.f(x), comp2.f(x))`.
* `"max"`: Return `Math.max(comp1.f(x), comp2.f(x))`.
* a function: Return `[comp1.f(x), comp2.f(x)].reduce(reducefunc)`, where `reducefunc` is the mode of `entity.f`.

Notes:

* In all cases, `this` within the component method refers to `entity`. In the list above, `comp1.f(x)` is just a shorthand, and it should really read `comp1.f.call(entity, x)`.
* Modes of `"some"` and `"every"` can be used to short circuit component method calls. For any other mode, all of the component methods will eventually be called.
* `"putarray"` ignores any arguments after the first. Every other mode will pass all arguments through to the component methods.