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
| Boost maximum level to N | Buildings of that type may be upgraded to N; their current levels do not change |
| Improve a profession | Applies the specified effective role bonus |
| Reduce construction cost | Reduces costs for the specified buildings; applicable discounts also affect upgrades |
| Increase storage | Improves matching storage buildings' capacity contribution |
| Advance to Age 2 | Opens the next age after the Town Hall requirement and quest are met |

Most level-cap branches currently go as high as **level 20**, but the available cap in your town is only the highest cap it has actually researched. Use `!cost <BuildingName>` to check it.

## Advancing to Age 2

Research the Town Hall's level 2 cap, pay for its upgrade and finish construction. A **completed level 2 Town Hall** allows the Advance to Age 2 technology to become eligible once its prerequisites are satisfied.

The current Age 2 quest requires **25,000 each of Wood, Ore, Food and Gold**, plus **25 completed buildings** while the goal is active. Completing it advances the town to Age 2. Higher-age ordinary technologies cannot appear early just because their direct prerequisites are done.

Town age, a particular building's appearance age and its numeric level are separate. Some buildings need their own age-related research and minimum level before their appearance advances.

## What is available at the start

The Town Hall, Tower, Lumbermill, Stonemason, Windmill, Fishing Hut, Farm, Nursery, Prospector Hut, Greenhouse and House begin unlocked. Streetlights are also available immediately. This does not grant all later level caps or improvements. Some starting unlocks retain an Age 2 label in the tree but are already granted in a new town.

## Reading the complete tree

The [Technology Branches directory](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Technology-Branches) contains a page for every branch, listing each technology, prerequisites, age, effects and quest requirements. Follow the prerequisite links backward to plan a route; you cannot directly select an arbitrary locked technology through a normal player command.

Current limitation: technologies labelled as improvements for **all roles** do not currently affect citizen statistics. The branch reference flags these entries. Role-specific improvements, building cost reductions, level caps and storage bonuses work through their own rules.

See [Quests and Objectives](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Quests-and-Objectives) for exactly what counts, especially collection, buying and selling.
