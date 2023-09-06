# Quick usage example

    UFX.audio.init()
    UFX.audio.makegainnode({ name: "main", })
    UFX.audio.setgain("main", 0.5)
    UFX.audio.loadbuffers({ startup: "startup.ogg", })  // Requires UFX.resource
    UFX.resource.onload = function () {
        UFX.audio.playbuffer("startup", { output: "main" })
    }

# Overview

`UFX.audio` provides convenience methods for invoking the methods of the underlying `AudioContext` object. Use `UFX.audio` to load audio files as `AudioBuffer` objects, create nodes as `AudioNode` objects, connect them together, set volume levels, and play them.

## `UFX.audio.init`

## `UFX.audio.setcontext`

## `UFX.audio.newcontext`

# Nodes

`AudioNode` objects created by `UFX.audio` are stored in `UFX.audio.nodes`. Any method of `UFX.audio` that takes a node can instead take a string. The following are equivalent:

    UFX.audio.setgain("main", 0.5)
    UFX.audio.setgain(UFX.audio.nodes.main, 0.5)

## `UFX.audio.makegainnode`

## `UFX.audio.makebuffernode`

## `UFX.audio.setgain`

## `UFX.audio.getgain`

# Buffers

`AudioBuffer` objects created by `UFX.audio` are stored in `UFX.audio.buffers`. Any method of `UFX.audio` that takes a buffer or node can instead take a string. The following are equivalent:

    UFX.audio.playbuffer("startup")
    UFX.audio.playbuffer(UFX.audio.buffers.startup)

## `UFX.audio.loadbuffers`

## `UFX.audio.playbuffer`