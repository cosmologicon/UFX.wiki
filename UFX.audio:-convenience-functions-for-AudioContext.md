# Quick usage example

    UFX.audio.init()
    UFX.audio.makegainnode({ name: "main", })
    UFX.audio.setgain("main", 0.5)
    UFX.audio.loadbuffers({ startup: "startup.ogg", })  // Requires UFX.resource
    UFX.resource.onload = function () {
        UFX.audio.playbuffer("startup", { output: "main" })
    }

# Overview

`UFX.audio` provides convenience methods for invoking the methods of the underlying `AudioContext` object. Use `UFX.audio` to load audio files as `AudioBuffer` objects, create nodes as `AudioNode` objects, connect them together, set volume levels, and play them. Buffers can be accessed as entries in `UFX.audio.buffers`, and nodes can be accessed in `UFX.audio.nodes`. Any method of `UFX.audio` that takes a buffer or node can instead take a string. The following are equivalent:

    UFX.audio.playbuffer("startup")
    UFX.audio.playbuffer(UFX.audio.buffers.startup)