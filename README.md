# Undercrown

**Three giant ant species for Minecraft Java Edition 26.4.1**

A Fabric mod by TheBotWhisperer

Drop a stack of sugar between two hills. Watch the first scouts carry it home, then follow the trail underground. Every queen keeps her own food supply, brood and workforce. If a rival kills her, her colony can no longer replace its losses.

[**Download the mod**](https://github.com/20eroyal/undercrown/releases/latest) · [Install Fabric](https://fabricmc.net/use/installer/)

## Before you play

**Start in a new world or make a backup.** Wild founding is on by default. Ants remove soil and ordinary stone, add dirt to hills and attack unnamed, unleashed chickens and rabbits. Excavation changes the world permanently. Built structures made from diggable materials and nearby farms can be affected. There is no claim protection. Removing the mod will not restore blocks.

1. Install Minecraft **Java Edition 26.4.1** and run it once. Use Java 25.
2. Install **Fabric Loader 0.20.1** for that version. Select the Fabric profile.
3. From the release's **Assets**, put the Undercrown **.jar** in that profile's `mods` folder. Leave the JAR intact. The automatically generated source archives do not install the mod. No separate Fabric API or resource pack is required.
4. For multiplayer, install the same JAR on the Fabric server and every client. Restart and join normally. Bedrock and vanilla clients are unsupported.

## Your first three colonies

For a quick demonstration, choose an open area of deep, level grassland. Stand on a clear 5 × 5 patch above at least nine layers of soil or ordinary stone. Use a wider buffer around anything you care about.

- Run `/ants found fire`. Move about 30 blocks east and use `/ants found garden`. Settle a third queen near a tree with `/ants found bullet`.
- Run `/ants pace 4` to watch the first generation develop. Place flowers near the meadow and toss sugar and raw chicken onto the ground between the colonies. Watch for amber and red loads in the workers' jaws.
- Use `/ants info` to compare nearby queens. Switch to Spectator mode with cheats enabled to follow the entrance ramp about eight blocks down. Look west for brood and east for stores. Larger colonies open another tier below.
- Restore `/ants pace 1` for ordinary play. At faster settings the colony consumes reserves faster, while walking and combat keep their usual speed.

Without commands, spend time in the Overworld near open ground. About once per minute the mod looks for an eligible site 36–67 blocks from a non-spectator player. Founding requires mob spawning and mob griefing. It can take several attempts. Four nearby queens stop further wild founding around that player.

## Take a side

Approach with sugar, honeycomb, sweet berries, an apple, raw chicken, beef, pork, mutton, rabbit or rotten flesh in hand. Right-click an ant to give one item to its colony. It remembers you as an ally until you hurt a nestmate. Other colonies still defend their territory. Right-click with an empty hand to inspect a colony. You can defend your allies, feed their young, supply a rival, or fight the queen.

| Command | Who can use it | Effect |
| --- | --- | --- |
| `/ants` or `/ants info` | Everyone | Nearby queens, workers, brood, food, excavated blocks, deliveries and kills |
| `/ants found fire`, `garden` or `bullet` | Host or operator | Start one colony where you stand |
| `/ants pace 1` to `/ants pace 12` | Host or operator | Change growth, upkeep and construction speed in the current dimension |
| `/ants wild off` or `/ants wild on` | Host or operator | Toggle new wild colonies in the Overworld. Existing colonies continue |
| `/gamerule minecraft:mob_griefing false` | Operator with cheats | Pause excavation and mound building, along with other mob griefing effects |

## Field notes

**Red imported fire ant · *Solenopsis invicta*.** Workers vary in size and recruit aggressively. A rounded mound covers the nest. Side galleries lead away from it, avoiding a central opening at the summit. We model the single-queen social form. [EFSA species review](https://efsa.onlinelibrary.wiley.com/doi/10.2903/j.efsa.2023.7998) · [Texas A&M fire ant FAQ](https://fireant.tamu.edu/manage/faq/)

**Black garden ant · *Lasius niger*.** Similar-sized workers spend early adulthood around brood. Foragers remember a rewarding patch for longer and recruit more nestmates to it. Flowers and trees stand in for sugar sources including nectar and aphid honeydew. [Nest excavation research](https://pmc.ncbi.nlm.nih.gov/articles/PMC2982035/) · [Recruitment experiments](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0044501)

**Bullet ant · *Paraponera clavata*.** Larger, slower workers seek tree bases and deliver powerful strikes. Natural founders favor sites near trees. The game approximates arboreal foraging at ground level. [Field study of tree-base nests and canopy foraging](https://pmc.ncbi.nlm.nih.gov/articles/PMC1615241/)

### What the simulation simplifies

These species meet in a fictional shared habitat. Giant bodies, hunting livestock, carrying food from fallen enemies back to the colony, and coordinated territorial raids are game mechanics. Ants can kill a player but do not abduct them. A kill can become a visible food parcel carried home. The prey itself does not ride on the worker.

Each queen starts with a small first workforce and founding reserves. Workers share sugar and protein. Protein supports egg laying and larval growth. The colony pays upkeep and can starve. Successful brood pass through egg, larva and pupa before joining the workforce. Queens and workers are actual entities. Food piles represent pooled reserves. Foraging also abstracts tiny prey and nectar, so workers can return with food without consuming a flower.

Nest growth uses a sequence of connected galleries, paid for by worker labor. It is bounded to about 19 blocks below the founding site and a few dozen active ants per colony. Trail memory stores a destination and fades. It does not simulate individual pheromone molecules. Caves, water, steep slopes and obstructions can interrupt paths. Activity depends on loaded, ticking chunks. Use open ground for best results.

## Tested build

The release JAR ran in a Minecraft 26.4.1 dedicated GameTest server with Fabric Loader 0.20.1. A 1,400-tick trial at colony pace 6 checked the commands, three species, mob-griefing control, excavation, worker emergence, food transport after the chambers opened and combat. In the final trial the three colonies dug 4,901 blocks and recorded 34 food deliveries between them. In a separate check with two simulated survival players at one nest, the player who offered sugar kept all 20 health points while the other fell to 8. Trust applies only to the colony you feed. The same colony code also ran in an isolated Fabric client. A save and reload preserved the queens, their reserves and their nest progress. Results vary with terrain, food and contact with rivals.

The custom entity has no migration rule for other versions of Minecraft. The log can show `No data fixer registered for undercrown:ant` on startup. Keep a world backup before changing versions.

This is an independent Minecraft mod. It is not an official Minecraft product and is not approved by or associated with Mojang or Microsoft.
