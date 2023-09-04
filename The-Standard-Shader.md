# Intro
The VRSL GI Standard Shader is a modification of the unity standard shader that was created to support 4 separate systems: VRSL GI, VRSL DMX, AreaLit, and LTCGI. They are designed to be used in combination to help with enhancing the real-time lighting in your VR clubs. Each system can be toggled on/off with appropriate keywords so you can use the ones you need as you see fit. The base features are exactly like standard shader, with a base GGX lighting model, lightmap support, detail maps, and emission support.
![](https://imgur.com/r9DvVJ7.png)

# VRSL GI

![](https://imgur.com/doWZ5z1.png)

This is the meat and potatoes of the shader. This is where you will set support for how the shader will react to the VRSL GI system. By default, this system is enabled. It can, however, be toggled off with `Enable VRSL GI` check mark at the top of the module.

![](https://imgur.com/XAXM2BA.png)

This module is separated into 3 regions. The regions listed from bottom to top are the "Base Diffsue", "Shadow Masking", and "Specular".

## Base Diffuse

![](https://imgur.com/OLM1ERf.png)

This region contains the base lighting settings for VRSL GI. There are 4 options you can set here:

- `Use Global Light Texture` - This is a toggle for a keyword that switches between trying to use the shader global variable version of the light texture or manually assigning one. For world shaders, it is recommended to assign the light texture directly (This texture is named `VRSL_GI_LightTextureWithCount`) as it provides an ever-so-slight performance boost. For avatars, you must use the global variable version as it is the only way to gain access to the texture in a world.
- `Strength` - The base strength of the GI lighting. Increase or decrease to control how much the GI system affects the lighting of this material.
- `Diffuse Mix` - Control how much the albedo texture blends with the lighting. This should be set to 1 by default. Decreasing it can create some interesting effects, however.
- `Diffuse Mode` - This sets the base shading calculations for this shader, for which there are 3:
   - `Diffuse Shading` - Regular diffuse shading. Good for realistic avatars and world lighting.
   - `Simple Tint` - No Shading at all. This simply tints material based on the average of all incoming GI sources. This can look good for avatars with shading already pre-baked into their textures.
   - `Toon` - Cel-Shaded style. This clamps the lighting between lit or unlit, creating a toon-like shading effect. This can look good for avatars that have a cartoony look but flat textures.


