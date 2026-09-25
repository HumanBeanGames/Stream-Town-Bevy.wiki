# Health and recovery

Use `!health` for your current and maximum health. Your maximum includes health earned from **all your profession levels**, including jobs you are not currently doing.

## Player health scaling

Every citizen starts with **100 base maximum health**, counted once. Each level after level 1 in any profession contributes extra health. Contributions are added across all professions and do not compound.

| Profession group | Extra maximum health per level after level 1 |
| --- | --- |
| Defender, Soldier, Ranger, Wizard, Necromancer, Paladin | 1 HP (1% of base health) |
| All other professions, including Ruler and Priest | 0.5 HP (0.5% of base health) |

Before research bonuses:

`maximum health = 100 + floor(0.5 × non-military levels gained + 1 × military levels gained)`

Here, “levels gained” means the sum of `(profession level − 1)` for every profession in the corresponding group above. Level 1 contributes no bonus. For example, Logger 11 adds 5 HP, Miner 21 adds 10 HP, and Defender 31 adds 30 HP, for **145 maximum health** in any job.

Fractional contributions combine before rounding down: Logger 2 and Miner 2 together add **1 HP**, even though either alone contributes only half a point.

For comparison, these totals assume **only one profession has been levelled** and every other profession remains at level 1:

| Level | 0.5% professions | 1% professions |
| --- | ---: | ---: |
| 1 | 100 | 100 |
| 2 | 100 | 101 |
| 3 | 101 | 102 |
| 10 | 104 | 109 |
| 100 | 149 | 199 |
| 1,000 | 599 | 1,099 |

**Citizen Health** research applies after this calculation and stacks additively with any active profession-specific health research. Each Citizen Health rank adds 5%, up to 20% across four ranks. For example, the 145-HP profession history above becomes **174 maximum HP** with all four ranks. These bonuses do not benefit enemies.

Changing professions keeps all health earned from levels. When your maximum increases, the increase is also added to current health. Switching jobs does not refill your health bar or discard another profession's health contribution.

## Healing and retreat

Citizens retreat toward the Town Hall below **25% health** and remain in recovery until fully healed. Priests and Paladins provide healing.

Every living citizen, including NPC recruits and Guardhouse defenders, passively regenerates **0.1% of their maximum health per second**, without spending Food. At 100 maximum HP this is 0.1 HP/second (1 HP every 10 seconds); at 1,000 maximum HP it is 1 HP/second. Fractional healing accumulates between updates. Regeneration stops at full health and cannot revive a dead citizen.

**Citizen Recovery** research adds 5% to regeneration per rank, up to 10%. With both ranks, passive regeneration becomes **0.11% of maximum health per second**. The same research also improves profession regeneration, while its Food requirement remains in place.

Profession bonuses add to this passive healing. Builder, Defender and Necromancer gain **0.001 health per second per profession level after level 1** as a profession regeneration bonus; at level 100 this adds 0.099 HP/second. These additional bonuses use town Food, so empty Food stock can prevent the bonus healing, but never the universal passive healing. Other current professions have no regeneration growth from their own levels.

The displayed Defence statistic currently does **not** reduce incoming attack damage; plan around actual health and healing.

## Death and revival

| Recovery option | Food from the town | Profession progress |
| --- | ---: | --- |
| `!revive` to revive yourself | 400 | Every profession level is halved, rounded down with a minimum of 1; its XP resets to zero |
| A Priest or Paladin uses `!revive <player>` | 200 | Every profession level is halved, rounded down with a minimum of 1; its XP resets to zero |
| Unattended automatic respawn after 10 minutes | 0 | Every profession level is halved, rounded down with a minimum of 1; its XP resets to zero |

All three methods apply the same level penalty and restore you to full health at the resulting maximum. For example, level 9 becomes 4, level 2 becomes 1, and level 1 stays 1. This reduces the health contributions from the affected professions. Paid revival skips the automatic respawn wait and requires enough shared Food; a failed attempt does not spend Food or reduce levels.

Guardhouse defenders have **half** the maximum health an ordinary Defender would have with the same profession history. [NPC recruits](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/NPC-Recruits) stay at profession level 1.

Building health follows a different formula and growth rate: see [Building Levels and Costs](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-Levels-and-Costs).
