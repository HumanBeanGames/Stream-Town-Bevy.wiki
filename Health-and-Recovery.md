# Health and recovery

Use `!health` for your current and maximum health. Your maximum includes health earned from **all your profession levels**, including jobs you are not currently doing.

## Player health scaling

Every citizen starts with **100 base maximum health**, counted once. Each level after level 1 in any profession contributes extra health. Contributions are added across all professions and do not compound.

| Profession group | Extra maximum health per level after level 1 |
| --- | --- |
| Defender, Soldier, Ranger, Wizard, Necromancer, Paladin | 1 HP (1% of base health) |
| All other professions, including Ruler and Priest | 0.5 HP (0.5% of base health) |

Before any effective role-specific research bonus:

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

If applicable, the active profession's role-specific health research is applied after this calculation; those research percentages add together. The current technologies described as affecting **all roles** do not currently change citizen statistics, so do not count their advertised global health bonuses in this table.

Changing professions keeps all health earned from levels. When your maximum increases, the increase is also added to current health. Switching jobs does not refill your health bar or discard another profession's health contribution.

## Healing and retreat

Citizens retreat toward the Town Hall below **25% health** and remain in recovery until fully healed. Priests and Paladins provide healing. Builder, Defender and Necromancer gain **0.001 health per second per profession level after level 1** from natural regeneration; at level 100 this is 0.099 health per second. Other current professions have no natural regeneration growth.

Natural regeneration uses town Food. Empty Food stock can prevent recovery. It is slow at low levels, so dedicated healers matter. The displayed Defence statistic currently does **not** reduce incoming attack damage; plan around actual health and healing.

## Death and revival

| Recovery option | Food from the town | Profession progress |
| --- | ---: | --- |
| `!revive` to revive yourself | 400 | Preserved |
| A Priest or Paladin uses `!revive <player>` | 200 | Preserved |
| Unattended automatic respawn after 10 minutes | No command required | Every profession level is halved, rounded down with a minimum of 1; its XP resets to zero |

Paid revival requires enough shared Food and restores the citizen to full health. Seek revival before the automatic respawn if you want to preserve your levels. Automatic respawn reduces the health contributions from all affected professions along with their levels.

Guardhouse defenders have **half** the maximum health an ordinary Defender would have with the same profession history. [NPC recruits](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/NPC-Recruits) stay at profession level 1.

Building health follows a different formula and growth rate: see [Building Levels and Costs](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-Levels-and-Costs).
