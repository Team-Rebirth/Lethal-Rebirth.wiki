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

- [Here you can check for vanilla interior weights](https://1a3.uk/games/lethal-company/diffs/?tab=3)

### Lethal Rebirth Weights & Chances

Only percents bc 98.68% = 9868/10000 weight, Mineshaft = Expanded Mineshaft, Facility = Expanded Facility

Facility for March = Level1Flow3Exits

Interiors like the Spooky Manor, Fractured Complex, and Deep Mines will generally be treated as alternatives to the Manor, Facility, and Mineshaft respectively as they cover very similar themes, have similar aesthetics, and thus fill the same nieches. They will commonly also have a lower chance than their vanilla counterparts.


| Interior          | Experiment. | Assurance | Vow    | Offense | March | Adamance | Rend  | Dine   | Titan  | Embrion | Artifice |
| ----------------- | ----------- | --------- | ------ | ------- | ----- | -------- | ----- | ------ | ------ | ------- | -------- |
| Facility          | 44.43%      | 37%       | 31.75% | 59.51%  | 22%   | 22.35%   | 1%    | 1.57%  | 13.93% | 6%      | 5%       |
| Manor             | 0.22%       | 0.66%     | 0.3%   | 0.6%    | 0%    | 2.2%     | 38.1% | 59.61% | 10%    | 1.5%    | 12.28%   |
| Mineshaft         | 0.99%       | 10%       | 46.5%  | 39.69%  | 0%    | 17.14%   | 5%    | 31.32% | 2457   | 12.23%  | 5%       |
| Deep Mines        | 0%          | 1.57%     | 1.21%  |         | 0%    | 15%      | 2%    |        | 15.37% | 9.2%    | 2.77%    |
| Office            | 11%         | 10%       | 0%     |         | 27%   | 8.5%     | 0%    |        | 2%     | 1.75%   | 15%      |
| Tower             | 5%          | 15%       | 4%     |         | 0%    | 2%       | 0%    |        | 8%     | 0%      | 1%       |
| Storehouse        | 17%         | 7%        | 3%     |         | 1.42% | 2%       | 0%    |        | 10%    | 1%      | 3%       |
| Backrooms         | 0.25%       | 0.5%      | 1%     |         | 0.1%  | 0.5%     | 0%    |        | 1%     | 0.5%    | 0.45%    |
| Fractured Complex | 21%         | 18%       | 11%    |         | 38%   | 18%      | 0.5%  |        | 10%    | 4.5%    | 4%       |
| Toy Store         | 0%          | 0%        | 0%     |         | 0%    | 4.5%     | 38%   |        | 0%     | 0%      | 4.5%     |
| Greenhouse        | 0%          | 0%        | 0.5%   |         | 9%    | 5.5%     | 0%    |        | 0%     | 1%      | 4%       |
| Spooky Manor      | 0.11%       | 0.22%     | 0.24%  | 0.19%   | 0%    | 0.7%     | 10%   | 7%     | 2.06%  | 0.82%   | 2%       |
| Rubber Rooms      | 0%          | 0.05%     | 0.4%   |         | 0.05% | 1.5%     | 2%    |        | 1%     | 0%      | 4%       |
| Grand Armory      | 0%          | 0%        | 0%     |         | 1.4%  | 0%       | 0%    |        | 1%     | 38%     | 3%       |
| Art Gallery       | 0%          | 0%        | 0%     | 0.01%   | 0.03% | 0.01%    | 1.4%  | 0.5%   | 0.07%  | 1%      | 12.5%    |
| Citadel           | 0%          | 0%        | 0.1%   |         | 1%    | 0.1%     | 2%    |        | 1%     | 22.5%   | 11.5%    |
