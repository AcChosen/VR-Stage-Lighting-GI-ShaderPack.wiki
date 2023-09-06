![](https://imgur.com/Bzj4XYg.png)

### [Youtube Tutorial](https://youtu.be/na6ceLXpDCI?si=NB5eDMzPMhiK4xJc)

# Light Type: Function

This is the second `Light Type` found on the VRSL GI Setup Script. The `Function` light type uses the `VRSL GI Function` script to be able to sample the "_Color" property of a material on a mesh. This is useful because it allows you to directly control the color of a GI Point through an animation or a script by animating or scripting the mesh/material that it's sampling from. The actual setup for the `VRSL GI Function` script will have its own page in the side bar and is where most of the explanation for this sampling trick will be found.

This page simply goes over the new properties found when switching the VRSL GI Setup Script to the `Function` light type.

### Variables and Functions

- `GI Function Script` - The VRSL GI Function script to be receiving data from. There is a corresponding `Find VRSL GI Function Script` which will find populate this field with the first instance of the VRSL GI Function Script it finds in the scene.