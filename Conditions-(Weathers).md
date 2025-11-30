We configure the probabilities of conditions using [WeatherRegistry by mrov](https://thunderstore.io/c/lethal-company/p/mrov/WeatherRegistry/). It uses a weight based system to determine weather probabilities. To make it easier to overview and maintain we have decided to make sure that the maximum total weight when all weathers are weighted should be 1000, allowing us to work with percents with one decimal. A weight of 505 should be equal to 50.5%.

Relational Weather Weights and Moon Weather Weights are also determined with this in mind, though the combination of them gets a little messy and can not be streamlined effectively like this.

Due to our [BetterFog Configuration](https://github.com/Team-Rebirth/Lethal-Rebirth/wiki/BetterFog), which features seperate presets for eclipsed and foggy weathers, we have deactivated all weathers that either combine or transition in/out of these conditions to prevent errors in BetterFog's autosync option.

> ℹ️ We have deactivated/blacklisted crossed-out weather conditions throughout this document.

If you are unfamiliar with the vanilla weather system, read [here about the weather types](https://lethal.miraheze.org/wiki/Weather) or look [here for the weather distribution](https://lethal.miraheze.org/wiki/Moons).

## WeatherTweaks

We also have WeatherTweaks installed, which adds weather uncertainty mechanics. `Foggy?` for example has a 67% chance to be foggy and a 33% chance to be something else. `Foggy/Blackout` would be a 50/50 change for either weather but we have disabled this uncertainty mechanic due to it being rather unintuitive and too certain to fulfill its purpose. Lastly, it can display `[UNKNOWN]` which simply withholds the chosen weather from you.

WeatherTweaks' difficulty multipliers have been disabled for better overview and control.

### Combined Weather Toolkit

This mod is used to replace all combined weathers with foggy in the mix as WeatherTweaks weathers can not be targeted by Better Fog due to the spaces they contain in the names. Additionally we use it to rename "Earthquakes" to "Seismic" and add the weather combination `Rainy + Flooded`.

This mod may also be used to give combined weathers more flavor in a future update (e.g. replacing Rainy + Flooded with Heavy Rain for example). We may also add more transitional weathers (e.g. stormy > Hurricane), and make new weather combinations in general (e.g. Forsaken + Eclipsed).

I wanted to carry Mrov's, the creator of WeatherRegistry/Tweaks and collaborator for the toolkit, apologies here:

> i had the misfortune of creating the tweaks
>
> i am sorry to everyone involved, including future me
>
> good luck
>
> [mrov](https://thunderstore.io/c/lethal-company/p/mrov/), 2025-10-27 22:32 in [the Combined Weather Toolkit's Discord Thread](https://discord.com/channels/1168655651455639582/1432472876237455572/1432482132357414933)

## Weather Weights & Multipliers

All weights should ideally always result in a total of 1000 weight, which makes it possible to control the chances very easily as 505 weight then equals 50.5% while 1000 equals 100.0%. 

- 1000 for all Weathers in Total
- 385 for Neutral Weathers | 38.5% chance for neutral weather conditions to occur on any moon.
- 120 for Transitional Weathers | 12% chance for transitional weathers to occur on any moon.
- 325 for Bad Weather | 34.5% of the available moons will have bad weather on average
- 150 for Combined Weathers | 15% of the available moons will have multiple bad weathers

Multipliers are applied to scrap amount (`Q`) and scrap value (`V`) when a weather condition is active on a moon, meant to encourage visiting moons during unfavorable weather. Multipliers are not meant to make moons with conditions appealing (unless you are really trying to get everything you can), but rather to somewhat mitigate the disadvantages they provide by offering minor compensation. Thus these multipliers generally tend to be more lackluster.

Here are general ideas we had in mind for it:

- You always get either more value or more scrap at any moon with a weather condition applied.
   - They balance each other out if one is lowered to still provide an advantage.
- Scrap value is primarily heightened when the interior is affected by the weather condition and potentially lowered if not.
- Scrap quantity is primarily increased when the exterior is affected by the weather condition and potentially lowered if not.
- Cloudy, while neutral, has a slight value increase as it increases the risk for a following bad weather.

### Neutral Weathers

| Weather    | Weight | Quantity | Value |
| ---------- | ------ | -------- | ----- |
| None       | 245    | ⨉1       | ⨉1    |
| Cloudy     | 140    | ⨉1       | ⨉1.05 |

### Bad Weathers

| Weather   | Weight | Quantity | Value |
| --------- | ------ | -------- | ----- |
| Foggy     | 50     | ⨉1.1     | ⨉1    |
| Rainy     | 50     | ⨉1       | ⨉1.05 |
| Flooded   | 40     | ⨉1       | ⨉1.2  |
| Stormy    | 40     | ⨉1       | ⨉1.2  |
| Eclipsed  | 20     | ⨉1       | ⨉1.2  |
| Blackout  | 40     | ⨉1.1     | ⨉1.1  |
| Seismic   | 40     | ⨉1       | ⨉1.05 |
| Hurricane | 40     | ⨉1       | ⨉1    |
| Forsaken  | 25     | ⨉1       | ⨉1.15 |

### Transitional Weathers

| Weather         | Weight | Quantity | Value |
| --------------- | ------ | -------- | ----- |
| None → Stormy   | 40     | ⨉1       | ⨉1.15 |
| Stormy → Rainy  | 40     | ⨉1       | ⨉1.1  |
| None → Blackout | 40     | ⨉1       | ⨉1.15 |

### Combined Weathers

| Weather                             | Weight | Quantity | Value |
| ----------------------------------- | ------ | -------- | ----- |
| Fog-Rainy (Foggy + Rainy)           | 20     | ⨉1.1     | ⨉1.05 |
| Fog-Flooded (Foggy + Flooded)       | 15     | ⨉1.1     | ⨉1.2  |
| Fog-Blackout (Foggy + Blackout)     | 10     | ⨉1.2     | ⨉1.1  |
| Rainy + Flooded                     | 15     | ⨉1       | ⨉1.25 |
| Rainy + Blackout                    | 10     | ⨉1       | ⨉1.2  |
| Stormy + Rainy                      | 30     | ⨉1       | ⨉1.25 |
| Stormy + Flooded                    | 5      | ⨉1       | ⨉1.4  |
| Stormy + Rainy + Eclipsed           | 8      | ⨉1       | ⨉1.4  |
| Stormy + Rainy + Flooded            | 4      | ⨉1       | ⨉1.4  |
| Stormy + Rainy + Flooded + Eclipsed | 4      | ⨉1.1     | ⨉1.4  |
| Eclipsed + Rainy                    | 15     | ⨉1       | ⨉1.25 |
| Eclipsed + Flooded                  | 7      | ⨉1.1     | ⨉1.3  |
| Eclipsed + Blackout                 | 7      | ⨉1.1     | ⨉1.3  |

### Weather Type Overview

- Any None: 335
- Any Cloudy: 140
- Any Foggy: 95
- Any Rainy: 166
- Any Flooded: 83
- Any Stormy: 171
- Any Eclipsed: 53
- Any Blackout: 116
- Any Earthquake: 40
- Any Hurricane: 40
- Any Forsaken: 25

## Relational Weights

> aka. Weather to Weather (w2w) Weights

- Cloudy has a heightened chance to become foggy, any rainy, any stormy, any flooded, and combinations involving them, reducing Forsaken.
- Eclipsed condition can not go to another eclipsed condition, being more likely to go to None or Blackout.
- Forsaken increases any Eclipsed/Blackout chance for next day, while Blackout increases the Forsaken chance.

> ℹ️ The numbers in the brackets show how much the weather weight varies from the default weights.

| To Weather / From Weather           | Cloudy to | Eclipsed to | Forsaken to |
| ----------------------------------- | --------- | ----------- | ----------- |
| None                                | 160 (-85) | 378 (+133)  | 187 (-58)   |
| Cloudy                              | 70 (-65)  | 50 (-85)    | —           |
| Foggy                               | 70 (+10)  | —           | —           |
| Rainy                               | 90 (+30)  | —           | —           |
| Flooded                             | 50 (+10)  | —           | —           |
| Stormy                              | 65 (+30)  | —           | —           |
| Forsaken                            | 5 (-20)   | 10 (-15)    | 35 (+10)    |
| Foggy + Rainy                       | 30 (+15)  | —           | —           |
| Foggy + Flooded                     | 25 (+10)  | —           | —           |
| Rainy + Flooded                     | 30 (+15)  | —           | —           |
| Stormy + Rainy                      | 75 (+45)  | —           | —           |
| Eclipsed                            | —         | 0 (-20)     | 30 (+10)    |
| Blackout                            | —         | 60 (+20)    | 70 (+10)    |
| Eclipsed + Rainy                    | —         | 0 (-15)     | 25 (+10)    |
| Eclipsed + Flooded                  | —         | 0 (-7)      | 12 (+5)     |
| Eclipsed + Blackout                 | —         | 0 (-7)      | 17 (+10)    |
| Stormy + Rainy + Flooded + Eclipsed | —         | 0 (-4)      | 7 (+3)      |

## Moon Based Weather

> Implemented as described here, yet not final.

We configured the weather to mostly match vanilla, also blacklisting some weathers for some moons and adjusting weights of weather to fit with difficulty, lore, and atmosphere.

Through combination with Relational Weather weights these weights can lead to underweight (<1000 total) or overweight (>1000 total) when the moon based weather modifies weathers not affected by the relational weights. Thus Rend, Titan, and Embrion currently have less easily readable weather chances. **(Don't mind me going crazy trying to figure this stuff out below)** 

Crossed out weathers have been blacklisted.

- March has a higher chance for cloudy (leading to more rainy weathers) and blacklisted Forsaken.
- The Blizzard planets (Rend, Dine, Titan, Artifice) have higher cloudy and lower none weights.
- Weathers that are not featured on some moons in vanilla have been removed too, being the main reason for less clear weather weights.

> ℹ️ The numbers in the brackets show how much the weather weight varies from the default weights.

| Weather / Category | March         | Dine      | Artifice  | Rend            | Titan           | Embrion         |
| ------------------ | ------------- | --------- | --------- | --------------- | --------------- | --------------- |
| None               | 0 (-245)      | 185 (-60) | 185 (-60) | 185 (-60)       | 185 (-60)       | 245 (-0)        |
| Cloudy             | 410 (+270)    | 200 (+60) | 200 (+60) | 200 (+60)       | 200 (+60)       | ~~140~~ (-140)  |
| Forsaken           | ~~-25~~ (-25) | —         | —         | —               | —               | —               |
| Any Rainy          | —             | —         | —         | ~~-176~~ (-176) | ~~-176~~ (-176) | ~~-176~~ (-176) |
| Any Flooded        | —             | —         | —         | ~~-83~~ (-183)  | ~~-83~~ (-83)   | ~~-83~~ (-83)   |
| Any Stormy         | —             | —         | —         | —               | —               | ~~-171~~ (-171) |
| Any Hurricane      | —             | —         | —         | —               | —               | ~~-60~~ (-60)   |
| Blacklist Overlap  | —             | —         | —         | +23             | +23             | +106            |


w2w Rend, Titan
Cloudy:
- None: 160 (-85)
- Cloudy: 70 (-65)
- Foggy: 70 (+10)
- ~~Rainy: 90~~ (-90)
- ~~Flooded: 50~~ (-50)
- Stormy: 65 (+30)
- Forsaken: 5 (-20)
- ~~Foggy + Rainy: 30~~ (-30)
- ~~Foggy + Flooded: 25~~ (-25)
- ~~Rainy + Flooded: 30~~ (-30)
- ~~Stormy + Rainy: 75~~ (-75)
- -> 300 Weight lost with filter

w2w Embrion
Forsaken:
- None: 187 (-58)
- Forsaken: 35 (+10)
- Eclipsed: 30 (+10)
- Blackout: 70 (+10)
- ~~Eclipsed + Rainy: 25~~ (-25)
- ~~Eclipsed + Flooded: 12~~ (-12)
- Eclipsed + Blackout: 17 (+10)
- ~~Stormy + Rainy + Flooded + Eclipsed: 7~~ (-7)



