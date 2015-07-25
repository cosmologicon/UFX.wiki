A simple entity/component system.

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

TODO: document the API