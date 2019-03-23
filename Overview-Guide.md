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

# Using The Graph Editor

Olive's smooth keyframe interpolation is based on the [Bézier curve](https://en.wikipedia.org/wiki/B%C3%A9zier_curve#Animation). The animation system is similar to [Blender's F-Curves](https://docs.blender.org/manual/en/latest/editors/graph_editor/fcurves/introduction.html). In this document, I will try my best to instruct on how to alter these curves in unique ways and provide examples.

Modified excerpt from [this review of Olive concerning keyframes](https://www.reddit.com/r/olive/comments/b284xt/my_experience_with_olive_editor/)

> The program brings a speedframe editor for a keyframe (in graphical format) that is VERY BAD, being horrible since selecting the keyframe to change the speed and **being almost impossible to make an "S" curve to smooth the animation**, I lost a lot of time to cheer and I think this is something crucial for the program being a huge differential for the competitors.

Creating interpolations such as the "S" curve is trivial. Animating requires practice to adapt to because there is no hand-holding.

**Default Movement Controls**

`Ctrl+Scroll` To scroll vertically

`Shift+Scroll` To zoom horizontally

---

**Standard Bézier interpolation**

This is an example the standard Bézier interpolation you will encounter by default as you animate. It is your job to ease the interpolation to your desire through the left and right handles.

![olive-editor_i8UMphid9X](https://user-images.githubusercontent.com/40442071/54862635-d9bba880-4cfa-11e9-98b8-d223053cd936.png)

---

**Horizontally Scale Keyframes**

Press `Shift+RMB` and drag the desired keyframe handle. Doing so would horizontally scale keyframes from both sides. In this picture, I pressed `Shift+RMB` and dragged the center keyframe's _left_ handle.

![image](https://user-images.githubusercontent.com/40442071/54862704-cd841b00-4cfb-11e9-9ec4-a57625ec567d.png)

You can also horizontally scale keyframes on individual handles as well by pressing `CTRL+Shift` and dragging the desired keyframe. In this example, I also dragged the center keyframe's _left_ handle to demonstrate the difference.

![olive-editor_eYwwWybnx8](https://user-images.githubusercontent.com/40442071/54862788-e9d48780-4cfc-11e9-9ab5-746f99750269.png)

---

**Moving an individual handle**

Hold `Ctrl` and drag the desired handle. The result should look like this:

![olive-editor_OpZAqp9UgT](https://user-images.githubusercontent.com/40442071/54862644-01ab0c00-4cfb-11e9-9114-58116a7d9593.png)
