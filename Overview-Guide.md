Instructions on Olive's functionalities. This is assuming you have already have knowledge on how to navigate Olive.

# Creating a Proxy
Not all computers are created equal. Therefore, Olive allows proxy editing of clips, up to 1/16th of the video's resolution.

> 1. Open the _Project_ window
> 2. Select the desired clip with `RMB`
> 3. "Proxy" > "Create Proxy"
> 4. Edit the following properties to your desire
>    - Dimensions
>    - Format
>    - Location
> 6. Press "OK"

# Changing Olive's Looks
Olive supports the `.css` and `.qss` formats for theming.

> 1. On the header menu, hover to **Tools**
> 2. Select **Preferences**
> 3. When you are on the preference window, select the **Appearance** tab 
> 4. Enter the directory link to your `.css`/`.qss` file
> 6. Press "OK"

A repository with Olive-specific themes can be found [here](https://github.com/ZoomTen/olive-themes).

# Using The Graph Editor

Olive's smooth keyframes use the [Bézier curve](https://en.wikipedia.org/wiki/B%C3%A9zier_curve#Animation), similar to [Blender's F-Curves](https://docs.blender.org/manual/en/latest/editors/graph_editor/fcurves/introduction.html). In this document, I will try my best to instruct on how to alter these curves in unique ways and provide examples.

Modified excerpt from [this review of Olive concerning keyframes](https://www.reddit.com/r/olive/comments/b284xt/my_experience_with_olive_editor/)

> The program brings a speedframe editor for a keyframe (in graphical format) that is VERY BAD, being horrible since selecting the keyframe to change the speed and **being almost impossible to make an "S" curve to smooth the animation**, I lost a lot of time to cheer and I think this is something crucial for the program being a huge differential for the competitors.

Creating the "S" curve is trivial in Olive and Blender. Animating requires practice because there is no hand-holding.

**Default Movement Controls**

`Ctrl+Scroll` To scroll vertically

`Shift+Scroll` To zoom horizontally

---

**Standard Bézier interpolation**

This is an example the standard Bézier interpolation you will encounter by default as you animate. It is your job to ease the interpolation to your desire through the left and right handles.

![olive-editor_i8UMphid9X](https://user-images.githubusercontent.com/40442071/54862635-d9bba880-4cfa-11e9-98b8-d223053cd936.png)

---

**Moving an individual handle**

In this example, I pressed `Ctrl` and dragged the center keyframe's _left_ handle.

![olive-editor_OpZAqp9UgT](https://user-images.githubusercontent.com/40442071/54862644-01ab0c00-4cfb-11e9-9114-58116a7d9593.png)

---

**Horizontally Scale Keyframes**

In this example, I pressed `Shift+RMB` and dragged the center keyframe's _left_ handle.

![image](https://user-images.githubusercontent.com/40442071/54862704-cd841b00-4cfb-11e9-9ec4-a57625ec567d.png)

You can also do the same for individual handles by pressing `CTRL+Shift` and dragging the desired keyframe. I also dragged the center keyframe's _left_ handle to demonstrate its difference from the picture above.

![olive-editor_eYwwWybnx8](https://user-images.githubusercontent.com/40442071/54862788-e9d48780-4cfc-11e9-9ab5-746f99750269.png)

---

**Smooth "Wave" Curve**

To make a wave curve, you need to have three keyframes
* One for the starting time
* One for the estimated midpoint (this is important if you want your keyframes to have smooth easing)
* One for the ending time

Drag a handle of the **center keyframe** to configure your interpolation. The closer it is to 90 degrees, the more "dramatic" your easing becomes.

![olive-editor_NymK2I9136](https://user-images.githubusercontent.com/40442071/54862898-8c413a80-4cfe-11e9-8374-f20caa22e00f.png)

---

**Smooth "S" Curve**

Like the "wave" curve, you also need three keyframes
* One for the starting time
* One for the estimated midpoint (this is important if you want your keyframes to have smooth easing)
* One for the ending time

In this example, I pressed `Shift` and dragged the center keyframe's _left_ handle to the right.

![olive-editor_Lys67sniRG](https://user-images.githubusercontent.com/40442071/54863077-f78c0c00-4d00-11e9-86c8-6830e1f050b5.png)

You can exaggerate the "S" curve by dragging the handle of the center keyframe without pressing `Shift`.

![olive-editor_xM8EidnRej](https://user-images.githubusercontent.com/40442071/54863313-50a96f00-4d04-11e9-8e23-19524f34907c.png)