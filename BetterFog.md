[BetterFog by ironthumb](https://thunderstore.io/c/lethal-company/p/ironthumb/BetterFog/) is a mod used to rework vanilla fog, allowing modpack curators to change color and density of fog, making presets that can automatically be enabled per the autosync function depending on moon and weather condition. 

> ℹ️ Some weather conditions, such as Wesley's overwrite the fog presets!

## Our Approach

We completely reworked BetterFog's configuration file as we found that, in its common configuration, it was generally too lenient in comparison to vanilla, especially on the snowy moons. Additionally, we wanted to use the fog coloration to make the environments more atmospheric and immersive, using lots of presets for the different moons and utilizing weather/moon scaling (/multipliers) sparingly.

### Weather & Moon Scaling

#### Weather Scaling

We took an approach of almost completely neglecting the weather fog density multipliers, only having them factor in very subtly for rainy, flooded, and stormy. For foggy and eclipsed we use custom presets.

- None: 1
- ~~DustClouds: 1~~
- Foggy: 1 (Unique Preset)
- Rainy: 1.001
- Flooded: 1.001
- Stormy: 1.002
- Eclipsed: 1 (Unique Preset)

#### Moon Scaling

Moon scaling (moon-based fog density multipliers) is also less relevant here but the primary distinction for moons using the same preset. Thus, for example, Assurance and Offense (which share the "Dust" preset with Embrion) have different moon scales, which leads to offense being quite a bit less foggy in comparison to Assurance.

- Gordion/Company: 1
- Experimentation: 1 (Unique Preset)
- Assurance: 1.02
- Vow: 1.143
- Offense: 0.92
- March: 1.05
- Adamance: 1.09
- Rend: 1.017
- Dine: 0.985
- Titan: 1 (Unique Preset)
- Artifice: 1 (Unique Preset)
- Embrion: 1.1

### The Presets

All presets are made with one, or a few, moons in mind. As we do not utilize weather scaling for foggy and eclipsed we established seperate presets for them.

For each preset like `Dust` there is a Foggy equivalent like `Foggy Dust` which only has increased fog density but is otherwise the same.

It also has to be acknowledged that on the snowy/blizzard moons, like Rend & Dine, there is a blizzard-like fog-condition, which kind of cycles between more and less density; Just like a blizzard when the wind blows at full strength and shortly calms only to be followed by another blow.


| Preset Name               | Where                                                           | Density   | Hue                  |
| ------------------------- | --------------------------------------------------------------- | --------- | -------------------- |
| `(Foggy) Experimentation` | For Experimentation.                                            | 650 (735) | r=0.45,g=0.35,b=0.25 |
| `(Foggy) Dust`            | For Assurance, Offense, and Embrion.                            | 650 (890) | r=0.35,g=0.25,b=0.25 |
| `(Foggy) Forest`          | For Vow & March.                                                | 700 (850) | r=0.05,g=0.23,b=0.3  |
| `(Foggy) Adamance`        | For Adamance.                                                   | 760 (930) | r=0.05,g=0.17,b=0.25 |
| `(Foggy) Blizzard`        | For Rend & Dine.                                                | 975 (980) | r=2.5,g=2.5,b=3      |
| `(Foggy) Titan`           | For Titan.                                                      | 925 (965) | r=0.7,g=0.9,b=1.1    |
| `(Foggy) Artifice`        | For Artifice.                                                   | 875 (975) | r==1,g=0.5,b=0.25    |
| `Eclipsed (Blizzard)`     | For `Eclipsed` on all **non-blizzard moons (/blizzard moons).** | 900 (970) | r=0.19,g=0.05,b=0    |
| `Eclipsed Experimentaion` (Planned)| For `Eclipsed` on Experimentation.                              | 720       | r=0.19,g=0.05,b=0    |
| `Eclipsed Artifice` (Planned)| For `Eclipsed` on Artifice.                                     | 950       | r=0.65,g=0.25,b=0.2  |

#### Standard Presets

We have maintained the 4 main default presets Better Fog adds and renamed them. We do not use them though.

| Preset Name           | Where   | Density       | Hue                  |
| --------------------- | ------- | ------------- | -------------------- |
| (Foggy/Misty) Default | Unused. | 735 (870/620) | r=0.19,g=0.28,b=0.37 |
| Mist                  | Unused. | 0             | r=1,g=1,b=1          |
