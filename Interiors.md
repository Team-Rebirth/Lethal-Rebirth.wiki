Our Modpack features the [Deepcore_Mines by Beaniebe](https://thunderstore.io/c/lethal-company/p/Beaniebe/Deepcore_Mines/), [Generic_Interiors by Generic_GMD](https://thunderstore.io/c/lethal-company/p/Generic_GMD/Generic_Interiors/), [LC_Office by Piggy](https://thunderstore.io/c/lethal-company/p/Piggy/LC_Office/), and [WesleysInteriors by Magic_Wesley](https://thunderstore.io/c/lethal-company/p/Magic_Wesley/WesleysInteriors/) as its extra interiors. All configuration is currently handled directly per [LethalLevelLoader by IAmBatby](https://thunderstore.io/c/lethal-company/p/IAmBatby/LethalLevelLoader/).

## Interiors List

Here a list of all interiors and their weights across moons.

- [Vanilla] Facility (aka. Factory, Level1Flow/Level1FlowExtraLarge/Level1Flow3Exits)
- [Vanilla] Manor (aka.Haunted Mansion, Level2Flow)
- [Vanilla] Mineshaft (Level3Flow)
- [Modded:Beanie] DeepcoreMines (deepmines)
- [Modded:Piggy] LC Office (OfficeDungeonFlow)
- [Modded:Generic] Tower (TowerFlow)
- [Modded:Generic] Storehouse (StorehouseFlow)
- [Modded:Generic] Liminal Facility (BackroomsFlow)
- [Modded:Wesley] Fractured Complex (FracturedComplexFlow)
- [Modded:Wesley] Toy Store (ToyStoreFlow)
- [Modded:Wesley] Greenhouse (GreenhouseFlow)
- [Modded:Wesley] Spooky Manor (SpookyManorFlow)
- [Modded:Wesley] Rubber Rooms (RubberRoomsFlow)
- [Modded:Wesley] Grand Armory (GrandArmoryFlow)
- [Modded:Wesley] Expanded Mineshaft (Level3FlowButCooler)
- [Modded:Wesley] Art Gallery (MuseumInteriorFlow)
- [Modded:Wesley] Atlantean Citadel (AquaticDungeonFlow)

## Interior Weights

No system behind it yet, might go with a similar approach to the weatherregistry configuration: Always make the interiors total at 10000 weight for each moon to be able to fine-tune their chances. Anything related to this is a complete WIP and is not yet at all implemented in the modpack; Only chance to the weights we did so far was set all weights to 0 for the vanilla mineshaft in favor of Wesley's expanded one. Other than that we gave some of Wesleys interiors miniscule chances on other vanilla moons as those rarely have Wesley's interiors featured.

Our goal with a reweighting of interiors would also be to come closer to how they are distributed in vanilla.

The vanilla Mineshaft always has a weight of 0 as we only want Wesley's expanded & improved variant to be active.

Moon:
- Facility:
- Manor:
- Mineshaft: 0
- DeepcoreMines:
- LC Office: 
- Tower:
- Storehouse:
- Liminal Facility:
- Fractured Complext:
- Toy Store:
- Greenhouse:
- Spooky Manor:
- Rubber Rooms:
- Grand Amory:
- Expanded Mineshaft:
- Art Gallery:
- Atlantean Citadel:

Default values Factory: Experimentation:300,Assurance:300,Vow:300,Adamance:300,Rend:5,Dine:7,Offense:300,Titan:300,Artifice:64,Liquidation:118,Embrion:300
Default values Manor: Experimentation:1,Assurance:3,Vow:3,Adamance:13,Rend:300,Dine:300,Offense:4,Titan:57,Artifice:151,Liquidation:300,Embrion:10
Default values Mineshaft: 
Experimentation:3,Assurance:40,Vow:250,Adamance:135,Rend:28,Dine:140,Offense:200,Titan:115,Artifice:213,Embrion:44

Vanilla weight per Moon:

- Rend: 5 factory, 300 Manor, 28 Mineshaft = 333
- Dine: 7 factory. 300 Manor, 140 Mineshaft = 447
- Titan: 300 factory, 57 Manor, 115 Mineshaft = 472
- Artifice: 64 factory, 151 manor, 213 mineshaft = 428
- Embrion: 300, 10, 44 = 354
- March: 100% factory, no weights (probably because of multiple fire exits feature)
- Adamance: 300 factory, 13 Manor, 135 Mineshaft = 448

**Vanilla Interior Weights & Chances**

`Weight (Percent)`

| Moon | Facility | Manor | Mineshaft |
|---|---|---|---|
| Experimentation | 300 (~98.7%) | 1 (~0.33%) | 3 (~0.987%) |
| Assurance | 300 (~87.5%) | 3 (~0.875%) | 40 (~11.66%) |
| Vow | 300 (~54.25%) | 3 (~0.54%) | 250 (~45.21%) |
| Offense | 300 (~59.52%) | 4 (~0.79%) | 200 (~39.68%) |
| March | ? (100%) | ? (0%) | ? (0%) |
| Adamance | ~66.96% | ~2.90% | ~30.13% |
| Rend | ~1.5% | ~90.1% | ~8.4% |
| Dine | ~1.57% | ~67.11% | ~31.32% |
| Titan | ~63.56% | ~12.08% | ~24.36% |
| Artifice |  ~14.95% | ~35.28% | ~49.77% |
| Embrion | ~84.75% | ~2.82% | ~12.43% |
| Liquidation | 118 (~28.23%) | 300 (~71.77%) | 0 (0%) |

Only weights bc 9869 = 98.68%, Mineshaft = Expanded Mineshaft

| Moon | Facility | Manor | Mineshaft | Deep Mines | Office | Tower | Storehouse | Backrooms | Fractured Complex | Toy Store | Greenhouse | Spooky Manor | Rubber Rooms | Grand Armory | Art Gallery | Atlantean Citadel |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Experimentation | 9868 | 33 | 99 |  |  |  |  |  |  |  |  |  |  |  |  |  |


- Deepcore Mines:
- Office: 
- Tower:
- Storehouse:
- Liminal Facility:
- Fractured Complex:
- Toy Store:
- Greenhouse:
- Spooky Manor:
- Rubber Rooms:
- Grand Amory:
- Art Gallery:
- Atlantean Citadel:

Assurance:
- Facility: 8750
- Manor: 88
- Mineshaft: 1162
- DeepcoreMines:
- LC Office: 
- Tower:
- Storehouse:
- Liminal Facility:
- Fractured Complext:
- Toy Store:
- Greenhouse:
- Spooky Manor:
- Rubber Rooms:
- Grand Amory:
- Expanded Mineshaft:
- Art Gallery:
- Atlantean Citadel:

Vow:
- Facility: 5425
- Manor: 54
- Mineshaft: 4521
- DeepcoreMines:
- LC Office: 
- Tower:
- Storehouse:
- Liminal Facility:
- Fractured Complext:
- Toy Store:
- Greenhouse:
- Spooky Manor:
- Rubber Rooms:
- Grand Amory:
- Expanded Mineshaft:
- Art Gallery:
- Atlantean Citadel:

Offense:
- Facility: 5259
- Manor: 79
- Mineshaft: 3968
- DeepcoreMines:
- LC Office: 
- Tower:
- Storehouse:
- Liminal Facility:
- Fractured Complext:
- Toy Store:
- Greenhouse:
- Spooky Manor:
- Rubber Rooms:
- Grand Amory:
- Expanded Mineshaft:
- Art Gallery:
- Atlantean Citadel:

March:
- Facility: 10000
- Manor: 0
- Mineshaft: 0
- DeepcoreMines:
- LC Office: 
- Tower:
- Storehouse:
- Liminal Facility:
- Fractured Complext:
- Toy Store:
- Greenhouse:
- Spooky Manor:
- Rubber Rooms:
- Grand Amory:
- Expanded Mineshaft:
- Art Gallery:
- Atlantean Citadel:

Adamance:
- Facility: 6696
- Manor: 290
- Mineshaft: 3013
- DeepcoreMines:
- LC Office: 
- Tower:
- Storehouse:
- Liminal Facility:
- Fractured Complext:
- Toy Store:
- Greenhouse:
- Spooky Manor:
- Rubber Rooms:
- Grand Amory:
- Expanded Mineshaft:
- Art Gallery:
- Atlantean Citadel:


Rend:
- Facility: 150
- Manor: 9010
- Mineshaft: 840
- DeepcoreMines:
- LC Office: 
- Tower:
- Storehouse:
- Liminal Facility:
- Fractured Complext:
- Toy Store:
- Greenhouse:
- Spooky Manor:
- Rubber Rooms:
- Grand Amory:
- Expanded Mineshaft:
- Art Gallery:
- Atlantean Citadel:

Dine:
- Facility: 157
- Manor: 6711
- Mineshaft: 3132
- DeepcoreMines:
- LC Office: 
- Tower:
- Storehouse:
- Liminal Facility:
- Fractured Complext:
- Toy Store:
- Greenhouse:
- Spooky Manor:
- Rubber Rooms:
- Grand Amory:
- Expanded Mineshaft:
- Art Gallery:
- Atlantean Citadel:

Titan:
- Facility: 6356
- Manor: 1208
- Mineshaft: 2436
- DeepcoreMines:
- LC Office: 
- Tower:
- Storehouse:
- Liminal Facility:
- Fractured Complext:
- Toy Store:
- Greenhouse:
- Spooky Manor:
- Rubber Rooms:
- Grand Amory:
- Expanded Mineshaft:
- Art Gallery:
- Atlantean Citadel:

Artifice:
- Facility: 1495
- Manor: 3528
- Mineshaft: 4977
- DeepcoreMines:
- LC Office: 
- Tower:
- Storehouse:
- Liminal Facility:
- Fractured Complext:
- Toy Store:
- Greenhouse:
- Spooky Manor:
- Rubber Rooms:
- Grand Amory:
- Expanded Mineshaft:
- Art Gallery:
- Atlantean Citadel:

Embrion:
- Facility: 8475
- Manor: 282
- Mineshaft: 1243
- DeepcoreMines:
- LC Office: 
- Tower:
- Storehouse:
- Liminal Facility:
- Fractured Complext:
- Toy Store:
- Greenhouse:
- Spooky Manor:
- Rubber Rooms:
- Grand Amory:
- Expanded Mineshaft:
- Art Gallery:
- Atlantean Citadel: