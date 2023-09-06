![](https://imgur.com/4bFwQ1c.png)

### [Youtube Tutorial](https://youtu.be/RC_Dv52dLIQ?si=V1FKqwhb7DSVEc7T)

# Light Type: Fixture

This is the default `Light Type` and describes the first 4 options in the `Light Type` drop-down menu on the VRSL GI Script. Those first 4 options include:
- `13CH`
- `13CH+ConeWidth`
- `5CH`
- `1CH`

These options correspond to the 3 basic fixture types that are available in the standard VRSL package.
As the default option, these types simply grab the data from the `Target DMX Light` and affect the GI Points color and position based on the data from that single VRSL Fixture.

The options for these are the same throughout, as was described in [this](https://github.com/AcChosen/VR-Stage-Lighting-GI-ShaderPack/wiki/VRSL-GI-(DMX):-The-GI-Setup-Script) tutorial.

One outlier, however, is the `1CH` fixture. This fixture also needs a given base color, which spawns a color picker right underneath the `Light Type` parameter when the `1CH` option is selected. It is recommended to try to have this base color match the one in the `Target DMX Light`.


