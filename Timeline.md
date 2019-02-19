Olive vertically divides video and audio strips into two regions. The top region is for video strips, the bottom region is for audio strips. The strip can be an image, video, audio, or build-in Olive effect. For overlapping strips, Olive will render the strips from top-to-bottom.

## Timeline Tools

The timeline has a number of tools available. Besides the pointer tool, each tool has an explicit function.

**Pointer Tool** `V`

Does all of the functions below, depending on the cursor's location in the timeline

**Edit Tool** `X`

The edit tool allows hotkey-editing of multiple selected strips.

**Ripple Tool** `B`

When you shrink or stretch a strip, Olive automatically ripple deletes the _right_ side of the strip.

**Razor Tool** `C`

Uses `LMB` to cut a strip.

**Slip Tool** `Y`

_Unfinished_

**Slide Tool** `U`

Restricts `LMB`to only sliding strips. The Slide Tool's purpose is to prevent accidental strip stretching.

**Hand Tool** `H`

Restricts `LMB` to only drag strips through the timeline.

**Transition Tool** `H`

The transition tool applies simple fades on strips

- Cross Dissolve: Applies a fade-in effect to selected video strip. Commonly used for overlapping video strips.
- Fade: Applies a linear, exponential, or logarithmic fade in/out effect to selected audio strips. 

## Effect Strips

Olive allows the user to add generic effect strips into the timeline.

**Video**

- Title: Adds a center title for the video
- Solid Color: Adds a back/foreground color
- Bars: Adds [SMPTE color bars](https://en.wikipedia.org/wiki/SMPTE_color_bars)

**Audio**

- Tone: Adds a persistent, adjustable _beep_
- Noise: Adds generated sine noise