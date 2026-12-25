# Undercrown

**Three giant ant species for Minecraft Java Edition 26.4.1**

A Fabric mod by TheBotWhisperer

Drop a stack of sugar between two hills. Watch the first scouts carry it home, then follow the trail underground. Every queen keeps her own food supply, brood and workforce. If a rival kills her, her colony can no longer replace its losses.

[**Download the mod**](https://github.com/20eroyal/undercrown/releases/latest) · [Install Fabric](https://fabricmc.net/use/installer/)

## Before you play

**Start in a new world or make a backup.** Wild founding is on by default. Ants remove soil and ordinary stone, add dirt to hills and attack unnamed, unleashed chickens and rabbits. Excavation changes the world permanently. Built structures made from diggable materials and nearby farms can be affected. There is no claim protection. Removing the mod will not restore blocks. Full-size networks can add hundreds of thousands of blocks and increase server load.

1. Install Minecraft **Java Edition 26.4.1** and run it once. Use Java 25.
2. Install **Fabric Loader 0.20.1** for that version. Select the Fabric profile.
3. From the release's **Assets**, put the Undercrown **.jar** in that profile's `mods` folder. Leave the JAR intact. The automatically generated source archives do not install the mod. No separate Fabric API or resource pack is required.
4. For multiplayer, install the same JAR on the Fabric server and every client. Restart and join normally. Bedrock and vanilla clients are unsupported.

## Watch the builders in 1.2

**Workers now build the hills.** Watch a worker gather a brown clod in its jaws, move within reach and put down one block. Builders work on both the main hill and its connected outposts. An interrupted job can pass to another worker.

To watch up close, stand on level grass over deep soil, run `/ants scale 25` and then `/ants found fire`. Look a few blocks north as the first chamber opens. Leave the pace at 1 to see each pickup. Use `/ants atlas` to track progress. A hill can take much longer to finish now, especially at full scale. Obstacles can leave gaps.

The soil supply is renewable. Gathering a clod leaves the source block intact. Excavation still changes the terrain and uses shared labor. The colony can starve, so keep it supplied.

Each surface block needs a living worker with a clod, a clear path to the target and support underfoot or on a nearby wall. The worker must be within 2½ blocks. Workers avoid occupied spaces. They may leave a site unfinished after repeated failed attempts. The queen still coordinates the shape of each hill. Use a smaller scale for a short play session.

## Grow a network

**Replace the previous JAR** on the server and each client. Newly founded colonies start at 100% scale. The mod gives queens from 1.0 a conservative 20% setting on first load. Their colonies can still alter nearby terrain.

For a full-size network, start in a deep, open plain with roughly 280 × 280 blocks of room and at least 125 blocks of sky above it. Enable cheats for the commands below. Keep the colony and its surroundings loaded. A simulation distance of 10 chunks or more near the queen gives the workers room to travel.

1. Run `/ants wild off` to avoid competitors, then stand on level grass and use `/ants found garden`. The mound will rise around the entrance 11 blocks south of your starting spot.
2. Bring sugar and meat, grow flowers nearby and watch the nursery. Try `/ants pace 4` to speed up a demonstration. Food shortages, nearby rivals, world height and obstacles can limit growth. Keep clear patches of at least 5 × 5 blocks available for new sites. At full size, a garden colony looks for sites roughly 88 blocks east or west and 88 blocks north or south of the queen. For fire ants, allow about 98 blocks in each direction. Dense carpets of flowers can prevent settlement.
3. Run `/ants atlas` to find the main crater, connected hills and delivery counts. Visit the queen eight blocks underground. Follow a branch from the nursery or pantry to a distant chamber and up its ramp.
4. For smaller grounds, use `/ants scale 25` **before founding** a colony. Even at 25%, leave roughly 120 × 120 blocks of open ground for outposts. Use `/ants growth off` to suspend new links and raised mounds. The original underground rooms can still be dug.

### Three neighboring rivals

For a quick demonstration, choose an open area of deep, level grassland. Stand on a clear 5 × 5 patch above at least nine layers of soil or ordinary stone. Use a wider buffer around anything you care about.

- Run `/ants found fire`. Move about 30 blocks east and use `/ants found garden`. Settle a third queen near a tree with `/ants found bullet`.
- Run `/ants pace 4` to watch the first generation develop. Place flowers near the meadow and toss sugar and raw chicken onto the ground between the colonies. Watch for amber and red loads in the workers' jaws.
- Use `/ants info` to compare nearby queens. Switch to Spectator mode with cheats enabled to follow the entrance ramp about eight blocks down. Look west for brood and east for stores. Larger colonies open another tier below. Close rivals limit each other’s surface growth.
- Restore `/ants pace 1` for ordinary play. At faster settings the colony consumes reserves faster, and builders work faster. Combat keeps its usual speed.

Without commands, spend time in the Overworld near open ground. About once per minute the mod looks for an eligible site 36–67 blocks from a non-spectator player. Founding requires mob spawning and mob griefing. It can take several attempts. Four nearby queens stop further wild founding around that player.

## Take a side

Approach with sugar, honeycomb, sweet berries, an apple, raw chicken, beef, pork, mutton, rabbit or rotten flesh in hand. Right-click an ant to give one item to its colony. It remembers you as an ally until you hurt a nestmate. Other colonies still defend their territory. Right-click with an empty hand to inspect a colony. You can defend your allies, feed their young, supply a rival, or fight the queen.

| Command | Who can use it | Effect |
| --- | --- | --- |
| `/ants` or `/ants info` | Everyone | Nearby queens, workers, brood, food, excavated blocks, deliveries and kills |
| `/ants atlas` | Everyone | Loaded colonies within 180 blocks, mound heights, outpost coordinates and return trips |
| `/ants scale 20` to `/ants scale 100` | Host or operator | Set the size of future fire and garden hills in this dimension |
| `/ants growth off` or `/ants growth on` | Host or operator | Pause or resume surface building and outpost construction |
| `/ants found fire`, `garden` or `bullet` | Host or operator | Start one colony where you stand |
| `/ants pace 1` to `/ants pace 12` | Host or operator | Change growth, upkeep and construction speed in the current dimension |
| `/ants wild off` or `/ants wild on` | Host or operator | Toggle new wild colonies in the Overworld. Existing colonies continue |
| `/gamerule minecraft:mob_griefing false` | Operator with cheats | Pause excavation and mound building, along with other mob griefing effects |

## Field notes

**Red imported fire ant · *Solenopsis invicta*.** Workers vary in size and recruit aggressively. A rounded mound covers the nest. Side galleries lead away from it, avoiding a central opening at the summit. We model the single-queen social form. [EFSA species review](https://efsa.onlinelibrary.wiley.com/doi/10.2903/j.efsa.2023.7998) · [Texas A&M fire ant FAQ](https://fireant.tamu.edu/manage/faq/)

**Black garden ant · *Lasius niger*.** Similar-sized workers spend early adulthood around brood. Foragers remember a rewarding patch for longer and recruit more nestmates to it. Flowers and trees stand in for sugar sources including nectar and aphid honeydew. [Nest excavation research](https://pmc.ncbi.nlm.nih.gov/articles/PMC2982035/) · [Recruitment experiments](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0044501)

**Bullet ant · *Paraponera clavata*.** Larger, slower workers seek tree bases and deliver powerful strikes. Natural founders favor sites near trees. The game approximates arboreal foraging at ground level. [Field study of tree-base nests and canopy foraging](https://pmc.ncbi.nlm.nih.gov/articles/PMC1615241/)

### How big are the hills?

The model uses a two-block worker for a representative 5 mm animal. This makes 1 cm in the field about four blocks in the game. Wild nests vary widely. The targets below apply to mature, unobstructed main hills. Edges vary with local terrain.

| Species | Full-scale target | Reference |
| --- | --- | --- |
| Black garden | About 160 blocks across and 120 high, with a central crater and winding stairs | [A field study](https://www.sciencedirect.com/science/article/pii/S0038071799001352) found a mean diameter of 40 cm and height of 30 cm. [NatureSpot](https://www.naturespot.org/species/small-black-ant) gives a worker range of 3.4–5 mm. |
| Red fire | About 180 blocks across and 95 high, with a closed dome and side tunnels | [UC IPM](https://ipm.ucanr.edu/TOOLS/ANTKEY/rifamnd.html) describes typical undisturbed domes about 18 inches across and 8–12 inches high. |
| Bullet | A low earthen lip up to about 20 blocks across, close to a trunk when available | The shape represents a [root-side nest](https://pmc.ncbi.nlm.nih.gov/articles/PMC1615241/). Its dimensions are a design choice. |

Researchers have documented [tunnels between neighboring fire ant nests](https://pmc.ncbi.nlm.nih.gov/articles/PMC12387039/). In Undercrown, all three species can build up to four smaller hills that share one queen. The four-branch pattern, staircases, exact opening shapes and shared delivery system are game mechanics. Only the large fire and garden mounds use the field-based proportions above.

### What the simulation simplifies

These species meet in a fictional shared habitat. Giant bodies, hunting livestock, carrying food from fallen enemies back to the colony, and coordinated territorial raids are game mechanics. Ants can kill a player but do not abduct them. A kill can become a visible food parcel carried home. The prey itself does not ride on the worker.

Each queen starts with a small first workforce and founding reserves. Workers share sugar and protein. Protein supports egg laying and larval growth. The colony pays upkeep and can starve. Successful brood pass through egg, larva and pupa before joining the workforce. Queens and workers are actual entities. Food piles represent pooled reserves. Foraging also abstracts tiny prey and nectar, so workers can return with food without consuming a flower.

Nest growth uses a sequence of connected galleries, paid for by worker labor. It is bounded to about 19 blocks below the founding site and a few dozen active ants per colony. Trail memory stores a destination and fades. It does not simulate individual pheromone molecules. Caves, water, steep slopes and obstructions can interrupt paths. Activity depends on loaded, ticking chunks. Use open ground for best results.

## Tests in Minecraft

### Version 1.2

- A garden colony at 25% scale reached a 30-block summit and raised four satellite mounds. The dedicated server test matched all 11,764 surface blocks to individual workers within reach, tracked carried soil and verified that a second worker finished a job after the first was removed. We checked a clear central shaft and walked the four routes programmatically. The test used loaded chunks, extra food and pace 5.
- The three-species trial included excavation, hunting or combat, food delivery, brood development, and player interactions with two simulated survival players. In a separate client world, a fire colony reloaded with all 933 existing placements and continued to 1,053.
- The full-size measurements below are from version 1.1. The new worker system takes longer, and actual coverage varies with accessible terrain.

### Version 1.1

We ran the release on Minecraft Java 26.4.1 with Fabric Loader 0.20.1. These are individual trials in controlled worlds.

- On a dedicated GameTest server a quarter-size garden colony opened four underground routes. We checked for a continuous floor, headroom, a raised mound and an open shaft at every destination. Workers brought food back on all four routes, completing 27 trips. We also tested both building controls.
- In an isolated Fabric client, a garden colony built a 160 × 159 block base with a central crater 120 blocks above the plain. The five hills together used 765,350 blocks. The workers delivered food 125 times, including 48 deliveries from outposts. The test used a prepared meadow, extra founding supplies, loaded chunks and accelerated time. The mod handled all construction and trips. Reopening the save preserved all four connections, worker counts, building totals and deliveries. The central 5 × 5 shaft was clear.
- On a clear dedicated test site the fire colony built a closed 95-block dome and four outposts. Workers made 32 deliveries from those outposts, including at least two from each hill. In a separate test a field planted with flowers every four blocks left no 5 × 5 founding patches. That colony built only its central mound.
- A separate three-species trial checked combat, brood maturation, excavation, food deliveries and the interaction between two simulated survival players and a colony. The queen remembered the player who offered sugar and her workers attacked the unallied visitor.

The custom entity has no migration rule for other versions of Minecraft. The log can show `No data fixer registered for undercrown:ant` on startup. Keep a world backup before changing versions.

This is an independent Minecraft mod. It is not an official Minecraft product and is not approved by or associated with Mojang or Microsoft.
