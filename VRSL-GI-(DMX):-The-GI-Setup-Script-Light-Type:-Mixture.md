![](https://imgur.com/wErgVCx.png)

### [Youtube Tutorial](https://youtu.be/6lQiEaNsfqw?si=3-_Zh04PY0g29or5)

# Light Type: DMX Mixture

This is the third `Light Type` for the VRSL GI Setup Script. The DMX Mixture is exactly what it says: It mixes the outputs of multiple DMX fixtures into one GI point. This is useful for combatting the limits of the lights. Instead of wasting 1 GI Point per fixture, you can have up to 7 fixtures share 1 GI point. This can look really good on static fixtures that are clumped together, or nearby movers that are far away or tucked in corners where their perceived light bounces would not leave their general area.

The fixtures that can be mixed do not all have to be the same type, however, their final output is the combination of all of them. Their output power is divided equally based on the `GI Intensity` field that is set on the GI Setup Script. A minimum of 2 fixtures is needed to mix, with a maximum of 7. Each fixture can have its own channel/universe and can have a light type of `13CH`, `5CH`, or `1CH`. 

### Variables and Functions

- `# of DMX Channels to Mix` - The number of DMX fixtures to mix. A minimum of 2 is required, with a maximum of 7 allowed for one point. As you increase/decrease this number, the list below for each light changes based on the number selected. Here are the settings for each light:
    - `DMX Channel` - The channel this fixture samples from.
    - `DMX Universe` - The universe the channel is located on.
    - `Light Type` - The type of light the fixture is. Can be `13CH`, `5CH` or `1CH`.
      - `Color Selection (1CH Only)` - Due to performance constraints, colors for 1CH are selected from a pre-lookup table rather than a color picker. A very large range of colors can be selected. There are also special colors chosen that are chosen to look as close to real-life fixtures as possible.
 