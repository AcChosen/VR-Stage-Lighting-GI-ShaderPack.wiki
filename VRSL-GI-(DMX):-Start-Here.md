![](https://imgur.com/m4Ug239.png)

### [Youtube Tutorial](https://youtu.be/6XMzmAwxmx8?si=yAsJom5sjvmuZMZw)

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

The avatar projector makes the GI system work on avatars without needing them to use a special shader. For now, we'll keep the settings default. You can find it here.

![](https://imgur.com/AwP3ZC4.png)

One thing you may notice as that the size of the projector is very small and it might also be positioned incorrectly like so:

![](https://imgur.com/4nnn52P.png)

You'll want to reposition the projector so that it's more in the center of the room like this:

![](https://imgur.com/RrHqnjK.png)

And then scale it up by playing with the `Near Clip Plane`, `Far Clip Plane`, and `Orthographic Size` respectively to get it surround the entire cube so that it can properly affect all avatars in the area.

![](https://imgur.com/yjC6Jv3.png)

# The Inverted Cube Material

Let's go ahead and get the material set up for the environment. Since our environment is just an inverted cube. We just need to make a new material and set it to the VRSL GI Standard Shader, then set the cube to use that material.

![](https://imgur.com/nKvd761.png)

In the material, let's go ahead and disable the specular module on the material. Our cube doesn't necessarily need to be shiny and it'll be easier for us to tell if the lighting is working with just diffuse lighting.

![](https://imgur.com/e9kRCXg.png)

After that, we'll need to point the `VRSL_GI_LightTextureWithCount` texture to the `VRSL Light Texture` slot so that our cube material can get the lighting GI data.

![](https://imgur.com/wOUwSUH.png)

# Optional: Setting Up Post Processing:
This scene is kind of bland and what can really make it nice is to add some post-processing. I find that the ACES color grading and a little bit of bloom make the lights really pop. In the VR Stage Lighting Package, you can find some basic post-processing prefabs here:

![](https://imgur.com/z6YYzGy.png)

Add these two prefabs to your scene.

![](https://imgur.com/M5EQ8D7.png)

Then add a Post-Processing script to your `Main Camera` object and set its Layer to the `PostProcessing` Layer. 

![](https://imgur.com/SS6Rba2.png)

You should now have some basic post-processing set up for your scene.

# Setting Up The Fixtures

Finally, we'll need to set up the fixtures. For the sake of speed, we're going to use a premade prefab that has the `VRSL_GI_Setup` script on a 13CH Mover Fixture.

You can find that prefab along with many others for other fixture types here:

![](https://imgur.com/Fo5TcOi.png)

Go ahead and drag that highlighted prefab in. Once you do that, you should have just about all the prefabs you need in your scene.

![](https://imgur.com/nkQ8xcU.png)

# Hooking Up The Fixture To The GI Manager

Before we start testing we need to hook the fixture we spawned to the GI Manager. We can do that by hitting this button here on the GI Manager script:

![](https://imgur.com/0zqwVcX.png)

This button, as its name implies, retrieves all the GI lights in the scene and adds them to its array like so:

![](https://imgur.com/iid7clC.png)

It also auto-populates itself into the GI Manager slot on each GI light it finds. 

![](https://imgur.com/dj3h3iS.png)

With both references populated, we are ready to start testing!

# Testing

When you hit play, the scene will be pitch black. This is because the light is turned off! Use your DMX software and Grid node to give the fixture some light, and the GI should start working automatically like so!

![](https://imgur.com/BHBfnT3.png)

This mover prefab has the GI point set up to follow the fixture's pan and tilt functions, so moving the light around should cause the GI point to follow along.

![](https://imgur.com/V7BdZof.png)

## Conclusion

You are more or less ready to go. Add some more fixtures from that prefab folder, patch them, and then hit the `Get All Lights` button on the GI manager to add them to the list. You can keep adding up to 32 lights by default. This limit can be raised, but it will require a restart of your editor. Information on that and more will be available in the other pages!

If you set up a stream panel to send the VRSL data in (like with the USharp Video Player Prefab), you can test out the GI in the world and see your avatar light up!

![](https://imgur.com/mSawZ7z.png)






