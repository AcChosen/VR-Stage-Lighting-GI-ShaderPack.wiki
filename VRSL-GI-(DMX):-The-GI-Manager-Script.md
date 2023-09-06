![](https://imgur.com/pp6upGy.png)

### [Youtube Tutorial](https://youtu.be/yQb5ySgckxI?si=oY3bqJhdmdhoHFFC)

# The VRSL GI Manager Script

The VRSL GI Manager Script is the heart of the VRSL GI system. It sends all the necessary GI data to the correct shaders and keeps track of the current status of all GI-enabled fixtures in the scene. It is also where global settings like setting the Max Light Count live as well as simple toggles for the system as a whole. Here is a comprehensive list of all the functions/variables for the GI Manager Script

### Variables and Functions

- `Enable GI` - A global toggle for the GI system. Disabling this will stop updating all the GI information. The GI system will still be rendering though, so be warned.

- `Maximum Number Of Lights` - This is a special slider that controls the maximum number of lights for a scene. This maximum is project-wide and requires a restart of the editor every time it changes. This is because the system uses shader arrays, which cannot have their sizes dynamically changed without restarting the entire rendering engine. Changing this will prompt the user to hit a button to apply the changes and automatically restart the editor. There is a hard-capped limit of 64 Lights you can set for a scene/project. The default limit is 32.

- "Current Max" - This is the current maximum number of lights the scene/project is set to. This will update after restarting the editor\.

- `Light Data Texture` - This is the data texture where the GI information is written to.
- `Light Data Texture Export` - This is the data texture where the data is converted into a readable format for shaders.
- `Get All GI Lights` - Gets a reference of all VRSL GI Fixtures in a scene and stores it into its array. Hit this button each time you add or remove a fixture.
- `Force Update GI TExture` - If you made a change to a VRSL GI Fixture and you can't see the changes, hit this button to force the data textures to update!
- `Global Offset` - Apply a global point offset to all VRSL GI Fixtures in the scene. This option simply applies edits to the offset parameter on each VRSL GI Fixture. It's good for giving you a nice baseline offset to start with.
- `Global Intensity` - Apply a global intensity value to all VRSL GI Fixtures in the scene. This option simply applies edits to the intensity parameter on each VRSL GI Fixture. It's good for giving you a nice baseline intensity to start with.
- `Number of GI Lights` - The current number of VRSL GI Fixtures. Updates in play mode.
- `Light Index *N*` - This is the list of VRSL GI Fixture scripts the manager has found in the scene.

When there is a light entry, you can see some information about the light in the list at the bottom of the manager for each light, including information about its pan/tilt status, intensity, dmx channel, transform, and more!






