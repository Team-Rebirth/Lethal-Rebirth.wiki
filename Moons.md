> This is planning for a future version! Currently we let all but moon balancing be handled by [BRB](https://thunderstore.io/c/lethal-company/p/ButteryStancakes/ButteRyBalance/wiki/)

In this page we intend to detail our vision and reasoning for the way we balance and add moons. WIP.

In general, our goal is to align interior chances and changes for moons with their lore, atmosphere, and more, drawing some decisions based on spawn chances of scrap, traps or enemies for example.

- `Facility` = `Expanded Facility`
- `Mineshaft` = `Expanded Mineshaft`
- `Paid`/`Free` & `Vanilla`/`Modded` tags go unmentioned.

| Moons              | Primary Interiors           | Tags                            | Size   | Scrap Count |
| ------------------ | --------------------------- | ------------------------------- | ------ | ----------- |
| 41 Experimentation | Facility, Fractured Complex | Wasteland, Canyon               | ⨉1     | 11-14       |
| 220 Assurance      | Facility, Fractured Complex | Canyon                          | ⨉1     | 12-15       |
| 56 Vow             | Mineshaft, Facility         | Valley, Jungle                  | ⨉1.15  | 12-14       |
| 21 Offense         | Office, Facility            | Canyon, Factory, Webbed         | ⨉1.25  | 14-18       |
| 61 March           | Fractured Complex, Office   | Valley, Jungle                  | ⨉1.6   | 16-20       |
| 20 Adamance        | Facility, Mineshaft         | Valley                          | ⨉1.18  | 19-23       |
| 85 Rend            | Toy Store, Manor            | Tundra, Mansion                 | ⨉1.6   | 18-26       |
| 7 Dine             | Manor, Rubber Rooms         | Tundra, Mansion, Blood          | ⨉1.8   | BRB         |
| 8 Titan            | Mineshaft, Deep Mines       | Tundra, Factory, Argon          | ⨉2.2   | BRB         |
| 5 Embrion          | Grand Armory, Citadel       | Jade, Factory, Argon            | ⨉1.6   | 19-27       |
| 68 Artifice        | Art Gallery, Manor          | Marsh, Military, Rocky, Mansion | ⨉1.8-2 | 31-37       |

See [here for vanilla values](https://lethal.miraheze.org/wiki/Moons).

See [here for concrete interior weights](https://github.com/Team-Rebirth/Lethal-Rebirth/wiki/Interiors).

Most of our balancing and design decisions in this modpack, such as the moon balance, is directed by [Minaxa's video: "The Problem With Lethal Company (and how to fix it)"](https://www.youtube.com/watch?v=QAmIlFehVVA) and [the ButteRyBalance mod by ButteryStancakes](https://thunderstore.io/c/lethal-company/p/ButteryStancakes/ButteRyBalance/wiki/) (which is included in our pack).

## Tutorial Moons

These moons are all for free and meant to introduce and establish the pack and the game as best as it can, serving different roles to do so.

### Experimentation

**Experimentation** has a key role as the beginner moon. Even people who likely play this pack for the first time are not unlikely to visit it, thus it also features the most important log entries (once implemented). It is not supposed to be a baseline for other moons and more so meant to be an introduction to the game and as such it is to be kept simple, basic, and easier than other moons. 

#### Key Features

- **[Interior Chances](https://github.com/Team-Rebirth/Lethal-Rebirth/wiki/Interiors#interior-weights)**: Facility is present almost 50% of the time while there are only few other interiors prominently featured.
- **No infestations**: Infestations, while an intriguing mechanics, are entirely unsuited for a beginner-friendly moon as they heavily impact interior balance and interaction with the enemies.
- **No Forest Keeper**: Forest Keepers are very unfitting on this moon as it features nearly no cover. Vow makes for a better introduction of them. Thus, their spawn chance is not just near null but true null for this pack.

### Assurance

**Assurance** will be this modpack's baseline. Always worthwhile for decent risk. It is less a tutorial and more a tell of what a profitable moon should look like and what you can expect in terms of difficulty as a baseline. Thus this is also the moon we altered the least, aside from its interior chances.

#### Key Features

- **[Interior Chances](https://github.com/Team-Rebirth/Lethal-Rebirth/wiki/Interiors#interior-weights)**: Features primarily the Facility with high chances for Generic's interiors.
- The Baseline for balancing; Profitable for the risk it provides.

### Vow

**Vow** is the moon meant to introduce the Brackens and Forest Keepers, but also the Mineshaft interior. It also has a higher interior variance, allowing for small chances for some more advanced interiors.

#### Key Features

- **[Interior Chances](https://github.com/Team-Rebirth/Lethal-Rebirth/wiki/Interiors#interior-weights)**: Vow primarily features the Mineshaft interior but also has decent chances for more advanced, harder interiors, which favor the Bracken.
- **No Traps**: No Turrets, Mines, and Spiketraps — With the bracken as the primary threat, traps undermine the learning experience against it and thus are disabled.
- **No Coilheads**: Coilhead x Bracken is an evil combination which beginners should not be subjected to, especially not on the moon meant to teach them the Bracken.
- **Ropeladder**: This ladders aids the escape from Forest Keepers when leaving through the Fire Exit, if you went and rolled it out beforehand. *Added using RebalancedMoonsBeta.*

## Intermediate Moons

These moons all amp up the difficulty in exchange for providing more profit and a more special experience.

### Offense

**Offense** is the mid tier's high risk & high reward moon, defined by the occurence of harder and more aggressive enemies as well as slight chances for harder interiors, providing a pretty good loot pool in exchange.

#### Key Features

- **[Interior Chances](https://github.com/Team-Rebirth/Lethal-Rebirth/wiki/Interiors#interior-weights)**: Offense has a very varied mix of generic and vanilla interiors with minor chances for the more advanced interiors to occur, featuring the second highest chance for the Office interior.
- HIGH RISK & HIGH REWARD: Surviving here won't be easy but you'll come home a good bit richer if you do!
- Secret Path: Marked by a silo, you may find a path to the fire exit…  *Added using RebalancedMoonsBeta.*

### March

**March** is a rainy, floral, and very extensive moon which is also reflected in its interior size; It relies on having 3 fire exits and an exterior that is worth exploring for them. In vanilla its interior choice is restricted to **Facility only** but as Lethal Rebirth adds multiple, spacious and expansive interior we have expanded March to feature those.

#### Key Features

- **[Interior Chances](https://github.com/Team-Rebirth/Lethal-Rebirth/wiki/Interiors#interior-weights)**: Spacious & lush is the motto here, so highest chances for the Greenhouse and a focus on Facility's spacious brother (Fractured Complex) and a certain office made total sense.
- Watertower: A watertower serves orientation on March, showing the way to a fire exit. *Added using RebalancedMoonsBeta.*

### Adamance

**Adamance** is not quite a high risk & high reward moon but more so the finisher of the free intermediate moons, bridging the gap between them and Embrion.

#### Key Features

- **[Interior Chances](https://github.com/Team-Rebirth/Lethal-Rebirth/wiki/Interiors#interior-weights)**: Adamance is the wild card, featuring a focus on the more casual interior but having note worthy chances for harder interiors.
- Cruiser friendlier terrain. *Added using RebalancedMoonsBeta.*

### Embrion

Our interpretation of Embrion will be one placing it between the intermediate and advanced moons as it costs to travel to and also is a secret moon. As it is Old Bird focused it was a no-brainer to put the Grand Armory as its main interior, followed by the Citadel (Factory-style) as both are styled to be factory-like, are made out of metal, look imposing, and offer this moon a more unique player experience. 

#### Key Features

- **[Interior Chances](https://github.com/Team-Rebirth/Lethal-Rebirth/wiki/Interiors#interior-weights)**: Grand and spacious, yet clearly metallic and factory-like are both the Grand Armory and the Citadel that can be found here most of the time.
- High Risk & High Reward.

## Advanced Moons

### Rend

We revert Rend to be more of a Manor moon again, as it was before Mineshafts were introduced. Fitting with this we added a higher chance for snowmen here, meant to be more signs of life. 

#### Key Features

- **[Interior Chances](https://github.com/Team-Rebirth/Lethal-Rebirth/wiki/Interiors#interior-weights)**: Rend primarily features the Toy Store and Manor interiors, fitting with its spawn chances for the Nutcracker.

### Dine

**Dine** is a massacre.

#### Key Features

- **[Interior Chances](https://github.com/Team-Rebirth/Lethal-Rebirth/wiki/Interiors#interior-weights)**: Most often the Manor & Rubber Rooms; Perfectly fitting for a place with body parts littered all over the place!

### Titan

The high tier Mineshaft & Deep Mines moon in accordance with lore, structure, and looks and the high risk and high reward planet.

#### Key Features

- **[Interior Chances](https://github.com/Team-Rebirth/Lethal-Rebirth/wiki/Interiors#interior-weights)**: A mining planet by lore should mostly be mineshafts, eh?

### Artifice

Artifice is **the finale** of the vanilla moons and as such it has the most equalized chances with a focus on the Manor, the Office, the Citadel, and of course the Art Gallery, which contains references to *everything* Lethal Company has to offer, including a focus on a not-implemented entity...

#### Key Features

- **[Interior Chances](https://github.com/Team-Rebirth/Lethal-Rebirth/wiki/Interiors#interior-weights)**: Artifice, as the final moon, has the interior weights closest to an equillibrium, always offering a new challenge for anyone seeking to scrap here.