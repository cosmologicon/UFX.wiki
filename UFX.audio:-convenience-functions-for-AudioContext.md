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

For very simple uses, where you just want to play sounds at full volume with no audio processing, then you don't need a node structure, and you can just call `playbuffer` with no option. For a typical video game setup, though, you might want at least a gain node for each category of sounds with separate volume controls (sound effects, music, dialog), using the `output` option to build the node tree appropriately. If you don't specify `output` then the node is connected to the main sink, `UFX.audio.context.destination`.

    UFX.audio.makegainnode("main", { gain: 1.0 })
    UFX.audio.makegainnode("sfx", { gain: 1.0, output: "main" })
    UFX.audio.makegainnode("music", { gain: 1.0, output: "main" })
    UFX.audio.playbuffer("level1", { output: "music" })

This creates the following node tree:

```mermaid
graph TD;
    level1[AudioBufferSourceNode<br>UFX.audio.nodes.level1_buffer]-->music[GainNode<br>UFX.audio.nodes.music];
    sfx[GainNode<br>UFX.audio.nodes.sfx]-->main[GainNode<br>UFX.audio.nodes.main];
    music[GainNode<br>UFX.audio.nodes.music]-->main[GainNode<br>UFX.audio.nodes.main];
    main[GainNode<br>UFX.audio.nodes.main]-->UFX.audio.context.destination;
```

Now, to adjust the music volume, call:

    UFX.audio.setgain("music", 0.5)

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