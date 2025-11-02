> ⚠️ WIP: Needs to be expanded by A LOT.

We use LateGameUpgrades GUI to allow player to buy their individual upgrades in a more independent way.

The lategame upgrades serve the purpose of both making gameplay more rewarding and nicer as well as allowing the team to get much more efficient, allowing for better survival and better scrap gain.

The lategame upgrades mod (config file called "moreshipupgrades.cfg") adds many upgrades but due to concerns in mod compatibility with some, and potential balancing issues, we have disabled quite a few of them.

## Alternative Currency System

We use the alternative currency system provided by LGU which uses "Player Credits". These are optained in a ratio to the quota you make and are exclusively used to either buy LGUs or convert into company credits.

- Quota to PC: 75 credits in quota equal 1 PC.
- Credits to PC: 25 credits equal 1 PC.
- PC to Credits: 1PC equals 1 credits.

Reworked the [Lategame_Upgrades](https://thunderstore.io/c/lethal-company/p/malco/Lategame_Upgrades/) to use the alternative currency, Player Credits (PC). 75 credits in a fulfilled quota equal one player credit, while 50 common credits are equal to one player credit. When converting PC to credits, you obtain 25 credits for each PC. The configuration for the item progression has also been extended to properly consider every apparatus for unlocking the next cheapest upgrade. Additionally, the deep pockets upgrade has been disabled and there have been price rebalances across the board to make most initial increments cost less for less effect, which is then balanced out with additional or more costly increments after.

## Upgrades

`0 = Auto Enabled`

Overview of all upgrades that are enabled to be bought or auto-enabled:

| Upgrade Name              | Price                      | Effect                                                                                                  | Shared/Individual | Reason                                                                                     |
| ------------------------- | -------------------------- | ------------------------------------------------------------------------------------------------------- | ----------------- | ------------------------------------------------------------------------------------------ |
| Back Muscles              | 250,750                | Reduces the carry weight of items.    | Individual        | Upgrade that is useful for any playstyle and makes sense for aiding in lategame. |
| Shared            |                                                                                            |
| Beekeper                  | 150,200,250,300            | Reduces the damage received by circuit bees.                                                            | Individual        |                                                                                            |
| Better Scanner            | 550,500,800                | Increases the scan distance.                                                                            | Individual        |                                                                                            |
| Bigger Lungs              | 100,450,500,550            | Boosts stamina time and regeneration.                                                                   | Individual        |                                                                                            |
| Carbon Kneejoints         | 50,100,100,150             | Increases crouching speed.                                                                              | Individual        |                                                                                            |
| Charging Booster          | 250,250,300,350            | Equips the radar booster with a charging station that goes on cooldown after use.                       | Shared            |                                                                                            |
| Discombobulator           | 250,400,400,550            | Stuns enemies around the ship.                                                                          | Shared            |                                                                                            |
| Drop Pod Thrusters        | 0                          |                                                                                                         |                   |                                                                                            |
| Fast Encryption           | 250                        | The signal transmitter will be able to transmit more text faster.                                       | Shared            |                                                                                            |
| Fedora Suit               | 650                        | Butlers will no longer attack you on their own.                                                         | Individual        |                                                                                            |
| Fusion Matter             | 75,125,200,400,150,400,400 | Allows you to keep some specific items when teleporting.                                                | Shared            |                                                                                            |
| Individual        |                                                                                            |
| Hunter                    | 0                          |                                                                                                         |                   |                                                                                            |
| Lethal Deals              | 250                        | At least one item will allways be on sale in the store.                                                 | Shared            |                                                                                            |
| Life Insurance            | 150,200,250,300            | Leaving a body behind will result in a lower penalty.                                                   | Shared            |                                                                                            |
| Lightning Rod             | 700                        | All lightning bolts will be redirected to the ships lightning rod.                                      | Shared            |                                                                                            |
| Malware Broadcaster       | 1000                       | Terminal codes will disable traps for a longer duration of time.                                        | Individual        |                                                                                            |
| Night Vision              | 250,325,450                |                                                                                                         |                   |                                                                                            |
| Oxygen Canisters          | 50,100,150,200             | Increases the time your oxygen will last.                                                               | Shared            |                                                                                            |
| Protein Powder            | 750,500                    | Increases the damage dealt by the shovel.                                                               | Individual        |                                                                                            |
| Quick Hands               | 50,100,125,150,200         | Decreases the interaction times of the player.                                                          | Shared            |                                                                                            |
| Reinforced Boots          | 200,200,300,400,500        | Reduces fall damage.                                                                                    | Shared            |                                                                                            |
| Rubber Boots              | 50,50,100,200              | Decreases the movement speed debuff of watery surfaces.                                                 | Shared            |                                                                                            |
| Running Shoes             | 600,500,700,800            | Increases the base running speed.                                                                       | Individual        |                                                                                            |
| Scrap Keeper              | 100,500,800,1000,1300      | If the whole team dies, each scrap item has a small chance of survival.                                 | Shared            |                                                                                            |
| Shutter Batteries         | 300,200,300,300            | The door is able to stay closed for longer.                                                             | Shared            |                                                                                            |
| Sick Beats                | 0                          |                                                                                                         |                   |                                                                                            |
| Sigurd Access             | 0                          | Allows Company buy chance to go up to 125% on any day (3%).                                             | Shared            | Rewards selling early sometimes, mixes up the gameplay loop & rewards attentionate players |
| Silver Bullets            | 750                        | Allow you to damage more enemies with the shotgun.                                                      | Shared            |                                                                                            |
| Sleight of Hand           | 100,150                    | The reload speed of weaponry is increased.                                                              | Shared            |                                                                                            |
| Stimpack                  | 250,300,450,600            | Increases the players max health.                                                                       | Individual        |                                                                                            |
| Strong Legs               | 100,150,200,250            | Increases the players jump height.                                                                      | Individual        |                                                                                            |
| Walkie GPS                | 175                        | Displays time and location when holding a walkie talkie.                                                | Shared            |                                                                                            |
| Weed Genetic Manipulation | 100,100,150,200            |                                                                                                         | Individual        |                                                                                            |
|                           |                            |                                                                                                         |                   |                                                                                            |


## Pricing System

[explanation missing]

## Disabled Upgrades

These upgrades are disabled for various reasons.

Interns are disabled.

| Upgrade Name        | Effect                                               | Reason                                                                                     |
| ------------------- | ---------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| Aluminium Coils           |  Upgrades the zapgun by increasing range, stun time and decreasing the cooldown and minigame difficulty. | Shared            | Simple stat boosts for an equipment item; Should ideally be unneeded or auto-unlocked |
| Bargain Connections       | Increases the amount that can be on sale at one time. | Upgrades should be immediate in effect. |
| Clay Glasses          | Increases the maximum distance at which you can spot a *Clay Surgeon*.            | Makes counterplay against the barber too easy, taking out what makes it a threat in the first place. |
| Climbing Gloves| Increases how fast you can climb up ladders.| We have ladder sprint; If implemented, auto enabled with a minor effect|
| Deeper Pockets      | Allows carrying more than one two-handed scrap item. | Rewards selling early sometimes, mixes up the gameplay loop & rewards attentionate players |
| Effective Bandaids  |   INcreases amount of health regenerated             | We already have NaturalHealthRegen to  improve this system                                                                                            |
| Efficient Engines| Decreases the price of moons.| Does not interact with gameplay mechanics. |
| Hiking Boots | Makes you go up slopes faster. | Does not make sense, is too specific. |
| Hollow Point| Increases showgrun damage | Shotgun does not need to do more damage. |
| Jet Fuel            |                                                      |                                                                                            |
| Jetpack Thrusters   |                                                      |                                                                                            |
| Landing Thrusters   |                                                      |                                                                                            |
| Lithium Batteries | Batteries of items will last a bit longer.| If you are in the lategame you will have learned how to manage batteries. Equipment is not meant to be entirely reliable in this game. |
| Locksmith           |                                                      |                                                                                            |
| Long Barrel               | 350,500,725                | Increases the shotguns range and damage ranges.                                                         | Individual        |                                                                                            |
| Medical Nanobots    |                                                      |                                                                                            |
| Midas Touch         |                                                      |                                                                                            |
| Quantum Disruptor   |                                                      |                                                                                            |
| Scavenger Instincts |                                                      |                                                                                            |
|                     |                                                      |                                                                                            |


| Market Influence          | 200,250,300                | Guruantees a mininum discount percentage for sales.                                                     | Shared            |         Can be tweaked in configs, no upgrade needed, does not make sense.                                                                                  |
| Mechanical Arms           | 250,375,550,700            | You can reach farther.                                                                                  | Individual        |                                                                                            |
| Particle Infuser          | 550,400,500                | Speeds up the teleporter.                                                                               | Shared            |                                                                                            |

| Traction Boots            | 100,100,150,250            | Increases the players traction on ground.                                                               | Individual        |                                                                                            |
