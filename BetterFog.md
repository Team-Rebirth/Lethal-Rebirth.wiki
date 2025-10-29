[BetterFog by ironthumb](https://thunderstore.io/c/lethal-company/p/ironthumb/BetterFog/) is a mod used to rework vanilla fog, allowing modpack curators to change color and density of fog, making presets that can automatically be enabled per the autosync function depending on moon and weather condition. 

> ℹ️ Some weather conditions, such as Wesley's & mrov's overwrite the fog presets!

## Our Approach

We completely reworked BetterFog's configuration file as we found that, in its common configuration, it was generally too lenient in comparison to vanilla, especially on the snowy moons. Additionally, we wanted to use the fog coloration to make the environments more atmospheric and immersive, using lots of presets for the different moons and utilizing weather/moon scaling (/multipliers) sparingly.

### Weather & Moon Scaling

We took an approach of almost completely neglecting the weather fog density multipliers, only having them factor in very subtly for rainy, flooded, and stormy. For foggy and eclipsed we use custom presets.

Moon scaling (moon-based fog density multipliers) is also less relevant here but the primary distinction for moons using the same preset. Thus, for example, Assurance and Offense (which share the "Dust" preset with Embrion) have different moon scales, which leads to offense being quite a bit less foggy in comparison to Assurance.

### The Presets

All presets are made with one, or a few, moons in mind. As we do not utilize weather scaling for foggy and eclipsed we established seperate presets for them.

For each preset like `Dust` there is a Foggy equivalent like `Foggy Dust`.

It also has to be acknowledged that on the snowy moons, like Rend & Dine, there is a blizzard-like fog-condition, which kind of cycles between more and less density; Just like a blizzard when the wind blows at full strength and shortly calms only to be followed by another blow.

| Preset Name | Where |
|---|---|
| `(Foggy) Experimentation` | It is the beginner moon and thus has more lenient fog. Its hue is also adapted to fit Experimentation more. |
| `(Foggy) Dust` | For Assurance, Offense, and Embrion. |
| `(Foggy) Forest` | For Vow & March. |
| `(Foggy) Adamance` | For adamance only due to the special foliage. |
| `(Foggy) Snow` | For Rend & Dine. |
| `(Foggy) Titan` | For Titan. |
| `(Foggy) Artifice` | For Artifice, to make for a more unique atmosphere. |
| `Eclipsed` | Used for eclipsed weather on all **non-blizzard moons.** |
| `Eclipsed Blizzard` | Used for eclipsed weather on all **blizzard moons.** |
| `Eclipsed Artifice` | Used for eclipsed weather on Artifice. |
