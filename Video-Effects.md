### NOTE: For now, Olive does not have a modular way of adding written shader effects.
### Current Olive compiles the shaders alongside the application.

---

Olive's effects are currently written in the `GLSL 1.10` Shader language and come in nodes. It is possible to mix nodes to make a desired effect (bloom, for example).

**Blend**
  - Alpha Over - Inputs a `blend` over `base`

**Block**
- Clip
- Gap

**Blur** - User can select between `box` and `Gaussian` blur

**Distort**
- Transform

**Generator**
- Solid - Adds a solid color

**Input**
- Audio Input
- Time
- Video Input

**Math**
- Math
- Trigonometry

**Output**
- Track
- Viewer

**Stylize**
- Drop Shadow
- Stroke

**Transition**
- Cross Dissolve
- Dip To Black