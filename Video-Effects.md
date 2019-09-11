The majority of Olive's video effects are written in the GLSL shading language.

- [GLSL Sandbox](https://glslsandbox.com) - GLSL Examples Gallery.
- Find more [GLSL shaders examples on GitHub](https://github.com/search?o=desc&q=glsl+shaders&s=updated&type=Repositories)

Writing shaders is another way to contribute to Olive if you do not know C++ programming.

- [Shader Editor](https://f-droid.org/en/packages/de.markusfisch.android.shadereditor/) - Create and edit GLSL shaders on your *Android* phone or tablet.

### List of Video Effects

> **NOTE**: Described effects are actual only for Olive `0.1.0` release:
>
> - https://github.com/olive-editor/olive/releases/tag/0.1.0
>
> Here are sources of built-in GLSL effects:
>
> - https://github.com/olive-editor/olive/tree/0.1.x/effects/shaders
> 
> Effects and their functionalities will change in the future!

- Blur
  - Box Blur
  - Directional Blur
  - Gaussian Blur
  - Radical Blur
- Color
  - Color Correction
  - Hue/Saturation/Brightness
  - Invert
  - Noise
- Distort
  - Bulge
  - Corner Pin
  - Crop
  - Fisheye
  - Flip
  - Ripple
  - Shake
  - Sphere
  - Tile
  - Transform
  - Wave
- Keying
  - Chroma Key
  - Color Finder
  - Luma Key
- Render
  - Solid
  - Text
  - Timecode
- Stylize
  - Chromatic Aberration
  - Cross Stitch
  - Emboss
  - Pixelate
  - Posterize
  - Toonify
  - Vignette
  - Volumetric Light

### How to Add Custom GLSL Video Effects

- *Add Effects to the Olive Video Editor*, Part 1
  [![Add Effects to the Olive Video Editor, Part 1](https://i.ytimg.com/vi/RFHHfSu7xqQ/hqdefault.jpg)](https://www.youtube.com/watch?v=RFHHfSu7xqQ)
- *Add Effects to the Olive Video Editor*, Part 2
  [![Add Effects to the Olive Video Editor, Part 2](https://i.ytimg.com/vi/fVZJQG-NR-o/hqdefault.jpg)](https://www.youtube.com/watch?v=fVZJQG-NR-o)

GLSL video effect for Olive consist of few files:

1. `<effect_name>.frag` - GLSL shader file of video effect;
2. `<effect_name>.xml` - video effect configuration file.

For adding to Olive effects files structure should look like:

```
../effects/
    ├ /COMMON/
    |   ├ common.frag
    |   └ common.vert
    └ /<effect_name>/
        ├ <effect_name>.frag
        └ <effect_name>.xml
```

It's possible group effects in some sub-folder; then structure would look like:

```
../effects/
    └ /<effects_group>/
        ├ /COMMON/
        |   ├ common.frag
        |   └ common.vert
        ├ /<effect1_name>/
        |   ├ <effect1_name>.frag
        |   └ <effect1_name>.xml
        └ /<effect2_name>/
            ├ <effect2_name>.frag
            └ <effect2_name>.xml
```

Path to `/effects/` folder depend on your platform:

- For *Linux*: `~/.local/share/olivevideoeditor.org/Olive/effects/`
- For *Windows* and *Mac*:
  1. Open the `Olive-Editor` installation/portable directory;
  2. There is a folder named `effects`.

Contents of `/COMMON/` is default for all custom GLSL effects:

- https://github.com/cgvirus/Olive-Editor-Community-Effects/tree/master/COMMON

---

**Community Effects Repositories**

- [_cgvirus'_ Olive Community Effects](https://github.com/cgvirus/Olive-Editor-Community-Effects)
- [_sweet-af's_ Artwo Effects](https://github.com/sweet-af/Olive-Editor-Artwo-Effects)
- [_MassiminoilTrace's_ VR 360° (rotation)](https://github.com/MassiminoilTrace/olivevideoeditor-VR-360-rotation)