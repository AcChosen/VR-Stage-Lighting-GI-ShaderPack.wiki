![](https://imgur.com/aIVs5n9.png)

### [Youtube Tutorial](https://youtu.be/6lQiEaNsfqw?si=3-_Zh04PY0g29or5)

# Light Type: Render Texture

This is the fourth and final `Light Type` for the VRSL GI Setup Script. This `Light Type` Allows you to directly sample a pixel from a render texture ( or a regular texture if you prefer). The coordinates for the sampling are set up in the GI Setup Script and are in pixels rather than UV coordinates. (0,0) is the bottom left corner of the texture.

The texture is set in the `VRSL_GI_LightTexture` (Both Horizontal and Vertical variations) custom render texture. You can get to the render texture by opening up the GI Manager in your scene and scrolling to the very bottom. The material settings for your selected custom render texture will be available there. The slot you are looking for is called `Render Texture For Sampling`.

![](https://imgur.com/ZstKWhI.png)

### Variables and Functions

- `Render Texture Coordinate X` - The X pixel coordinate of texture you intend to sample (0 = far left).
- `Render Texture Coordinate Y` - The Y pixel coordinate of the texture you intend to sample (0 = very bottom).