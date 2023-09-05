![](https://imgur.com/m4Ug239.png)

### NOTE: This guide assumes you have purchased the VRSL GI system from Gumroad and have verified your license. This guide also assumes you know how VRSL's DMX system works and have set up DMX enabled rigs and worlds in VRChat before. If not, then please look at the [VR Stage Lighting Wiki"s Getting Started With DMX](https://github.com/AcChosen/VR-Stage-Lighting/wiki/VRSL-DMX:-Start-Here) page.

### Requirements:
To run VRSL GI DMX you'll need the following packages.
- VR Stage Lighting
- VR Stage Lighting - GPU Readback Add-On (Not required for all features, but some example scenes make use of them)
- VRSL GI ShaderPack
- VRSL GI (DMX Ver.)


***
# Intro

Hello, and thank you for purchasing VRSL GI! This page will guide you on how to set up a fresh VRSL GI project and get it up and running with DMX as quickly as possible. If you want more in-depth details on other features of VRSL GI, please look at the other pages under the DMX section. There will also be a video tutorial covering most of what is covered here. 

### The Example Scenes

If you want to just start playing with it, there are example scenes for both `Horizontal` and `Vertical` modes in `Packages\com.acchosen.vrsl-dmx-gi\Runtime`. Open them, open your grid node and DMX software of choice and hit start. All the fixture are pre-patched with different examples of different use cases of VRSL GI!

# Getting Started (Setting Up the Scene):

Once you have all the packages imported and properly set up, you'll be ready to begin setting up a basic scene. This guide will show you how to get a dark scene with a box, a single mover light with GI, and a projector for avatars.

First, we'll go ahead and set up a basic scene with an inverted cube, a dark starry sky box, and VRSL Setup with a TekOSC Horizontal Grid Reader. Both the inverted cube mesh and the starry sky box can be found the base VR Stage Lighting package.

![](https://imgur.com/a9KLsnQ.png)

![](https://imgur.com/5OaewJy.png)


VRSL GI can light entire scenes on its own, so we're starting with a very dark scene so we can see the effect a lot more clearly.


# The VRSL GI Manager

The first prefab we'll need to import is the VRSL GI Manager. It can be found here:

![](https://imgur.com/mQipP9j.png)


Drag the `Horizontal` variant into your scene. 

This is where you can see where your GI-enabled fixtures where their information is being fed into. By default, it's being fed into a texture called `VRSL_GI_LightTextureWithCount`. This is the texture we'll want to reference when we set up our materials. We'll go over this panel later on another page.

![](https://imgur.com/8hzCwt2.png) 

Once you've got the panel imported into your scene, you're going to want to pull in the avatar projector.

# The Avatar Projector

The avatar projector makes the GI system work on avatars without needing them to use a special shader. for now we'll keep the settings default. you can find it here.

![](https://imgur.com/AwP3ZC4.png)

# The Inverted Cube Material

Let's go ahead and get the material set up for the environment. Since our environment is just an inverted cube. We just need to make a new material and set it to the VRSL GI Standard Shader, then set the cube to use that material.

![](https://imgur.com/nKvd761.png)

In the material, let's go ahead and disable the specular module on the material. Our cube doesn't necessarily need to be shiny and it'll be easier for us to tell if the lighting is working with just diffuse lighting.

![](https://imgur.com/e9kRCXg.png)

After that, we'll need to point the `VRSL_GI_LightTextureWithCount` texture to the `VRSL Light Texture` slot so that our cube material can get the lighting GI data.

![](https://imgur.com/wOUwSUH.png)

# Setting Up The Fixtures

Finally, we'll need to set up the fixtures. For the sake of speed, we're going to use a premade prefab that has the `VRSL_GI_Setup` script on a 13CH Mover Fixture.

You can find that prefab along with many others for other fixture types here:

![](https://imgur.com/Fo5TcOi.png)

Go ahead and drag that highlighted prefab in. Once you do that, you should have just about all the prefabs you need in your scene.

![](https://imgur.com/nkQ8xcU.png)

# Hooking Up The Fixture To The GI Manager

The first thing we need to do before start testing is actually hooking the fixture up to the GI Manager. 








