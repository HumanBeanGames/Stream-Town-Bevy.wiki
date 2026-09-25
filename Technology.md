# Technology and the tech tree

Research is shared by the town. It unlocks building types, raises their level caps and provides upgrades. A technology normally needs all of its prerequisite technologies, the correct town age and completion of its own quest.

## The research cycle

1. A ballot offers up to three eligible technologies.
2. Joined players vote with `!vote 1`, `!vote 2` or `!vote 3`.
3. The winning choice becomes the active town goal.
4. The town completes **all** objectives shown for that goal.
5. The technology unlocks and the next research choice can begin.

The research ballot lasts **60 seconds after the first vote**; an untouched ballot waits for participation. Each citizen can vote once. The highest total wins; a tie favours the earlier option on the ballot.

**Specialized!** is a deepest available choice along the tree. **Fundamental!** is a shallowest available choice. The remaining option is another eligible technology. A long-term specialisation and a basic town improvement can therefore appear together.

## Unlock, level cap, upgrade and age

| Research wording | Meaning |
| --- | --- |
| Unlock a building | The type becomes available to place; you still pay and construct it |
| Level Cap N | Buildings of that type may be upgraded to N; their current levels do not change |
| Improve a profession | Applies the specified effective role bonus |
| Discount N | Reduces construction and upgrade costs for the named building types |
| Storage Capacity N | Improves matching storage buildings' capacity contribution; the town's base capacity stays the same |
| Advance to Age 2 | Opens the next age after the Town Hall requirement and quest are met |

Every levelled building available through the current research tree has a complete ladder to **level 20**, including Nursery, Prospector Hut, Greenhouse, Guardhouse and Paths. The available cap in your town is only the highest cap it has actually researched. Use `!cost <BuildingName>` to check it. Decorations are not levelled; the unavailable Forge has no research branch.

Early building branches offer levels **2–10 in Age 1**, then **11–20 in Age 2**. This includes the Farm and Fishing Hut, which are now starting buildings. Buildings unlocked in Age 2 retain their Age 2 requirements throughout their ladders.

Numbered bonuses describe their effect: for example, **Ore Storage Discount 1** reduces Ore Storage construction and upgrade costs by 5%, while **Ore Storage Capacity 1** increases the capacity provided by Ore Storage buildings by 5%. Further ranks require the preceding rank of that same bonus as well as the listed building research. Discounts and percentage bonuses add together rather than compound.

The regeneration buildings and Guardhouse have four discount ranks, reached through their level 3, 8, 13 and 18 caps. Each grants a further 5% discount, for 20% in total. Cap research permits an upgrade; paying for and constructing the upgrade remains a separate step.

## Advancing to Age 2

Research the Town Hall's level 2 cap, pay for its upgrade and finish construction. A **completed level 2 Town Hall** allows the Advance to Age 2 technology to become eligible once its prerequisites are satisfied.

The current Age 2 quest requires **25,000 each of Wood, Ore, Food and Gold**, plus **25 completed buildings** while the goal is active. Completing it advances the town to Age 2. Higher-age ordinary technologies cannot appear early just because their direct prerequisites are done.

Town age, a particular building's appearance age and its numeric level are separate. Some buildings need their own age-related research and minimum level before their appearance advances.

## What is available at the start

The Town Hall, Tower, Lumbermill, Stonemason, Windmill, Fishing Hut, Farm, Nursery, Prospector Hut, Greenhouse and House begin unlocked. Streetlights are also available immediately. This does not grant all later level caps or improvements. Starting unlocks are labelled Age 1 and need no prerequisite research.

## Reading the complete tree

The [Technology Branches directory](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Technology-Branches) contains a page for every branch, listing each technology, prerequisites, age, effects and quest requirements. Follow the prerequisite links backward to plan a route; you cannot directly select an arbitrary locked technology through a normal player command.

**Citizen Health**, **Citizen Recovery** and **Citizen Movement** apply across professions and stack with profession-specific research. All ranks together grant +20% maximum health, +10% health regeneration and +4% movement speed. Recovery improves both the free passive regeneration and any profession regeneration. Enemies receive none of these bonuses. The former citizen defence research now grants health, since the displayed Defence statistic does not reduce incoming damage.

See [Quests and Objectives](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Quests-and-Objectives) for exactly what counts, especially collection, buying and selling.
