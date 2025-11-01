> This is planning for a future version!

Our Modpack features the [Deepcore_Mines by Beaniebe](https://thunderstore.io/c/lethal-company/p/Beaniebe/Deepcore_Mines/), [Generic_Interiors by Generic_GMD](https://thunderstore.io/c/lethal-company/p/Generic_GMD/Generic_Interiors/), [LC_Office by Piggy](https://thunderstore.io/c/lethal-company/p/Piggy/LC_Office/), and [WesleysInteriors by Magic_Wesley](https://thunderstore.io/c/lethal-company/p/Magic_Wesley/WesleysInteriors/) as its extra interiors. All configuration is currently handled directly per [LethalLevelLoader by IAmBatby](https://thunderstore.io/c/lethal-company/p/IAmBatby/LethalLevelLoader/).

## Interiors List

Here is a list of all interiors featured in this modpack with all name variants and such that you may encounter/find. The "Rarity" is simply orientation; Common interiors are usually among the most likely ones on many moons while uncommon interiors only have low chances and max. 1-2 moons that are an exception to this. Rare interiors do not have any moons they have high chances on.

| Vanilla/Modded | Creator | Name(s)                               | Dungeon Flow                                     | Rarity   |
| -------------- | ------- | ------------------------------------- | ------------------------------------------------ | -------- |
| Vanilla        | Zeekers | Facility (aka. Factory)               | Level1Flow/Level1FlowExtraLarge/Level1Flow3Exits | Disabled |
| Vanilla        | Zeekers | Manor (aka. Haunted Mansion)          | Level2Flow                                       | Uncommon |
| Vanilla        | Zeekers | Mineshaft                             | Level3Flow                                       | Disabled |
| Modded         | Beanie  | Deep Mines (aka. Deepcore Mines)      | deepmines                                        | Uncommon |
| Modded         | Piggy   | Office                                | OfficeDungeonFlow                                | Rare     |
| Modded         | Generic | Tower                                 | TowerFlow                                        | Common   |
| Modded         | Generic | Storehouse                            | StorehouseFlow                                   | Common   |
| Modded         | Generic | Backrooms (aka. Liminal Facility)     | BackroomsFlow                                    | Uncommon |
| Modded         | Wesley  | Fractured Complex                     | FracturedComplexFlow                             | Common   |
| Modded         | Wesley  | Toy Store                             | ToyStoreFlow                                     | Uncommon |
| Modded         | Wesley  | Greenhouse                            | GreenhouseFlow                                   | Rare     |
| Modded         | Wesley  | Spooky Manor (aka. Dilapidated Manor) | SpookyManorFlow                                  | Uncommon |
| Modded         | Wesley  | Rubber Rooms                          | RubberRoomsFlow                                  | Rare     |
| Modded         | Wesley  | Grand Armory                          | GrandArmoryFlow                                  | Rare     |
| Modded         | Wesley  | Expanded Facility                     | ExpandedFacility                                 | Common   |
| Modded         | Wesley  | Expanded Mineshaft                    | Level3FlowButCooler                              | Common   |
| Modded         | Wesley  | Art Gallery                           | MuseumInteriorFlow                               | Rare     |
| Modded         | Wesley  | Atlantean Citadel                     | AquaticDungeonFlow                               | Rare     |

- [Preview for all of Wesley's Interiors](https://thunderstore.io/c/lethal-company/p/Magic_Wesley/WesleysInteriors/)
- [Preview for the Deepcore Mines](https://thunderstore.io/c/lethal-company/p/Beaniebe/Deepcore_Mines/)
- [Preview for Generic's Interiors](https://thunderstore.io/c/lethal-company/p/Generic_GMD/Generic_Interiors/)
- [Preview for LC Office](https://thunderstore.io/c/lethal-company/p/Piggy/LC_Office/)

## Interior Weights

No system behind it yet, might go with a similar approach to the weatherregistry configuration: Always make the interiors total at 10000 weight for each moon to be able to fine-tune their chances. Anything related to this is a complete WIP and is not yet at all implemented in the modpack; Only chance to the weights we did so far was set all weights to 0 for the vanilla mineshaft in favor of Wesley's expanded one. Other than that we gave some of Wesleys interiors miniscule chances on other vanilla moons as those rarely have Wesley's interiors featured.

Our goal with a reweighting of interiors would also be to come closer to how they are distributed in vanilla.

The vanilla Mineshaft always has a weight of 0 as we only want Wesley's expanded & improved variant to be active.

### Vanilla Interior Weights & Chances

`Weight (Percent)`

| Moon            | Facility      | Manor         | Mineshaft     |
| --------------- | ------------- | ------------- | ------------- |
| Experimentation | 300 (~98.7%)  | 1 (~0.33%)    | 3 (~0.987%)   |
| Assurance       | 300 (~87.5%)  | 3 (~0.875%)   | 40 (~11.66%)  |
| Vow             | 300 (~54.25%) | 3 (~0.54%)    | 250 (~45.21%) |
| Offense         | 300 (~59.52%) | 4 (~0.79%)    | 200 (~39.68%) |
| March           | ? (100%)      | ? (0%)        | ? (0%)        |
| Adamance        | 300 (~66.96%) | 13 (~2.90%)   | 135 (~30.13%) |
| Rend            | 5 (~1.5%)     | 300 (~90.1%)  | 28 (~8.4%)    |
| Dine            | 7 (~1.57%)    | 300 (~67.11%) | 140 (~31.32%) |
| Titan           | 300 (~63.56%) | 57 (~12.08%)  | 115 (~24.36%) |
| Artifice        | 64 (~14.95%)  | 151 (~35.28%) | 213 (~49.77%) |
| Embrion         | 300 (~84.75%) | 10 (~2.82%)   | 44 (~12.43%)  |
| Liquidation     | 118 (~28.23%) | 300 (~71.77%) | 0 (0%)        |

### Lethal Rebirth Weights & Chances

Only weights bc 9869 = 98.68%, Mineshaft = Expanded Mineshaft, Facility = Expanded Facility

Facility for March = Level1Flow3Exits

Interiors like the Spooky Manor, Fractured Complex, and Deep Mines will generally be treated as alternatives to the Manor, Facility, and Mineshaft respectively as they cover very similar themes, have similar aesthetics, and thus fill the same nieches. They will commonly also have a lower chance than their vanilla counterparts.

| Interior          | Experimentation | Assurance | Vow  | Offense | March | Adamance | Rend | Dine | Titan | Embrion | Artifice |
| ----------------- | --------------- | --------- | ---- | ------- | ----- | -------- | ---- | ---- | ----- | ------- | -------- |
| Facility          | 4443            | 3700      | 3175 | 5951    | 2200  | 2235     | 100  | 157  | 1393  | 600     | 500      |
| Manor             | 22              | 66        | 30   | 60      | 0     | 220      | 3810 | 6011 | 1000  | 150     | 1228     |
| Mineshaft         | 99              | 1000      | 4650 | 3969    | 0     | 1714     | 500  | 3132 | 2457  | 1223    | 500      |
| Deep Mines        | 0               | 157       | 121  |         | 0     | 1500     | 200  |      | 1537  | 920     | 277      |
| Office            | 1100            | 1000      | 0    |         | 2700  | 850      | 0    |      | 200   | 175     | 1500     |
| Tower             | 500             | 1500      | 400  |         | 0     | 200      | 0    |      | 800   | 0       | 100      |
| Storehouse        | 1700            | 700       | 300  |         | 142   | 200      | 0    |      | 1000  | 100     | 300      |
| Backrooms         | 25              | 50        | 100  |         | 10    | 50       | 0    |      | 100   | 50      | 45       |
| Fractured Complex | 2100            | 1800      | 1100 |         | 3800  | 1800     | 50   |      | 1000  | 450     | 400      |
| Toy Store         | 0               | 0         | 0    |         | 0     | 450      | 3800 |      | 0     | 0       | 450      |
| Greenhouse        | 0               | 0         | 50   |         | 900   | 550      | 0    |      | 0     | 100     | 400      |
| Spooky Manor      | 11              | 22        | 24   | 19      | 0     | 70       | 1000 | 700  | 206   | 82      | 200      |
| Rubber Rooms      | 0               | 5         | 40   |         | 5     | 150      | 200  |      | 100   | 0       | 400      |
| Grand Armory      | 0               | 0         | 0    |         | 140   | 0        | 0    |      | 100   | 3800    | 300      |
| Art Gallery       | 0               | 0         | 0    | 1       | 3     | 1        | 140  |      | 7     | 100     | 1250     |
| Citadel           | 0               | 0         | 10   |         | 100   | 10       | 200  |      | 100   | 2250    | 1150     |
