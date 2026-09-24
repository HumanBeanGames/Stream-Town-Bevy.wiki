# Health and recovery

Use `!health` for your current and maximum health. Your maximum depends on your **current profession's level**, rather than the sum of levels in all your jobs.

## Player health scaling

All current professions start at **100 maximum health at level 1**. Each further level adds a percentage of that original base; the percentage does not compound.

| Profession group | Extra maximum health per level after level 1 |
| --- | --- |
| Defender, Soldier, Ranger, Wizard, Necromancer, Paladin | 1% of base health |
| All other professions, including Ruler and Priest | 0.5% of base health |

Before any effective role-specific research bonus:

`maximum health = base health + floor(base health × growth rate × (level − 1))`

| Level | 0.5% professions | 1% professions |
| --- | ---: | ---: |
| 1 | 100 | 100 |
| 2 | 100 | 101 |
| 3 | 101 | 102 |
| 10 | 104 | 109 |
| 100 | 149 | 199 |
| 1,000 | 599 | 1,099 |

Fractional health is rounded down, so a 0.5% profession will not gain a visible whole point every level. If applicable, role-specific health research is applied after this calculation; those research percentages add together. The current technologies described as affecting **all roles** do not currently change citizen statistics, so do not count their advertised global health bonuses in this table.

Changing professions recalculates maximum health from the destination profession's saved level. An increase in maximum also adds that increase to current health; a decrease caps current health at the new maximum. Switching jobs does not simply refill your health bar.

## Healing and retreat

Citizens retreat toward the Town Hall below **25% health** and remain in recovery until fully healed. Priests and Paladins provide healing. Builder, Defender and Necromancer gain **0.001 health per second per profession level after level 1** from natural regeneration; at level 100 this is 0.099 health per second. Other current professions have no natural regeneration growth.

Natural regeneration uses town Food. Empty Food stock can prevent recovery. It is slow at low levels, so dedicated healers matter. The displayed Defence statistic currently does **not** reduce incoming attack damage; plan around actual health and healing.

## Death and revival

| Recovery option | Food from the town | Profession progress |
| --- | ---: | --- |
| `!revive` to revive yourself | 400 | Preserved |
| A Priest or Paladin uses `!revive <player>` | 200 | Preserved |
| Unattended automatic respawn after 10 minutes | No command required | Every profession level is halved, rounded down with a minimum of 1; its XP resets to zero |

Paid revival requires enough shared Food and restores the citizen to full health. Seek revival before the automatic respawn if you want to preserve your levels.

Guardhouse defenders have **half** the maximum health an ordinary Defender would have at the same profession level. [NPC recruits](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/NPC-Recruits) stay at profession level 1.

Building health follows a different formula and growth rate: see [Building Levels and Costs](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-Levels-and-Costs).
