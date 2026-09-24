# Combat and enemies

Protect the Town Hall while citizens build the economy. Defenders and later military professions fight automatically; Priests and Paladins support the town with healing. Buildings and citizens can be attacked, so plan routes and defences before the first night.

## Night waves

During the night, waves begin immediately and repeat about every **two minutes**, with spawns spread over a short interval. The ordinary wave size is the town's citizen count, clamped to **at least 2 and at most 25**, before event modifiers. Ordinary NPC recruits count toward this total; dedicated Guardhouse defenders do not. The count includes citizens who are currently dead.

**Pacify** halves that wave size, rounding up. **Invasion** multiplies it by 1.5, rounding up. These also halve or double Gold from credited monster kills respectively.

## Enemy health scales with the town

An enemy's maximum health is set when it spawns:

`enemy health = base health + floor(0.2 × number of non-enemy citizens)`

Every current ordinary enemy type uses this population increase. Five citizens add 1 HP; 50 add 10 HP; 100 add 20 HP. This health count includes ordinary recruits, dead citizens and dedicated Guardhouse defenders. Guardhouse defenders are excluded from **wave size**, but not from this separate **health** calculation.

The final monster-raid boss uses a different rule: **the larger of 1,000 HP and 50 × the wave-scaling citizen count**. Existing enemies do not receive a live health increase every time someone joins.

## Defences and rewards

Walls block movement; Gates provide controlled crossings for citizens. Towers automatically fire at nearby enemies every three seconds when a target is available. A level 1 Tower deals **2 damage** per arrow. Each further building level adds 20% of its base damage, rounded down: levels 1–3 deal 2, level 4 deals 3, and level 6 deals 4.

During **Fortify**, the Town Hall uses the same firing interval with **3 base damage** and 20% of base damage added per further Town Hall level, rounded down. Guardhouses provide a dedicated Defender instead of firing arrows.

Both Towers and the Fortify Town Hall have **17 fine (base) units of arrow range**. Range is the shortest horizontal Euclidean distance from the enemy's position to the nearest edge of the building's **pathfinding box**. Rotation turns that box with the building. Around corners, the range boundary curves at the same 17-unit distance.

Only a final hit credited to a living citizen awards monster Gold and kill-quest progress. NPC fighters can receive credit; Tower and Town Hall arrows cannot. This makes citizens important even behind strong fixed defences.

Citizen damage and action speed scale with profession level; see [Roles](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Roles). The displayed Defence stat currently does not reduce attack damage. Injured citizens retreat below 25% health; see [Health and Recovery](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Health-and-Recovery).

## Enemy reference

The following values are base health before the population bonus and normal Gold for a credited citizen kill, before event modifiers.

| Enemy | Base HP | Damage per attack | Attack interval | Gold |
| --- | ---: | ---: | ---: | ---: |
| Goblin | 15 | 1 | 1 second | 15 |
| Goblin Boss | 50 | 2 | 1 second | 1,000 |
| Battering Ram | 50 | 20 | 2 seconds | 500 |
| Blargul | 5 | 5 | 3 seconds | 50 |
| Necro Slasher | 10 | 1 | 1 second | 150 |
| Necro Stalker | 10 | 1 | 1 second | 150 |
| Skeleton | 10 | 1 | 1 second | 300 |
| Minotaur | 25 | 3 | 1 second | 250 |
| Minotaur Boss | 1,000 | 30 | 1 second | 10,000 |

Battering Rams target buildings. Other enemies can threaten both structures and citizens. Different camps supply different enemy mixes; a defended approach and nearby healers help workers remain productive.

## Special encounters

A host's game master can queue a **Monster Raid** after the first-hour lock. It runs through waves and ends with a boss. This is separate from the voted **Invasion** community modifier.

The **Fish God** encounter can also be queued by a game master. The public `!praise` command and its Channel Points mapping are currently unimplemented, so do not spend points expecting that command to complete the encounter.

See [Community Events](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Community-Events), [NPC Recruits](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/NPC-Recruits), and [Quests and Objectives](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Quests-and-Objectives).
