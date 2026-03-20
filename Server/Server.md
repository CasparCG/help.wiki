> [!WARNING]
> **This wiki is no longer maintained.** The contents have moved to the new CasparCG documentation site at **[casparcg.com/docs/wiki](https://casparcg.com/docs/wiki)**. Please update your bookmarks.


[[/images/CasparCG_Server.jpg|alt=]]

1. Input: [Producers](Producers) read, render and play content such as videos, animations, images and audio to a frame (and/or audio) buffer, known as a layer.

1. Transform: The [[Mixer|Server: Mixer]] Module takes the layers from one or several producers and performs various video and audio transformations such as color transforms, de-interlacing, scaling, transitions, image adjustments and audio adjustments on each layer before compositing them together (and optionally re-interlace them.)

1. Output: [Consumers](Consumers) then receive the composited frames and displays them on a specified output, for example a window on the computer monitor or an SDI card.
All functionality is controlled via network commands sent with the [[AMCP|AMCP-Protocol]] Protocol, either by the CasparCG Client Software, or by your own custom software or a command prompt.