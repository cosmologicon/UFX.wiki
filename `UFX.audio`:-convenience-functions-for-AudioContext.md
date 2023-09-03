# Quick usage example

    UFX.audio.init()
    UFX.audio.makegainnode({ name: "main", })
    UFX.audio.setgain("main", 0.5)
    UFX.audio.loadbuffers({ startup: "startup.ogg", })  // Requires UFX.resource
    UFX.resource.onload = function () {
        UFX.audio.playbuffer("startup", { output: "main" })
    }

# Overview

The `UFX.audio` object provides convenience methods for invoking the methods of the underlying `AudioContext` object (referred to as `UFX.audio.context`).