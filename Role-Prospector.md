# Prospector

Finds new Ore deposits from a completed Prospector Hut. Miners collect the Ore afterward.

[All roles](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Roles) · [Workplaces](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Roles-and-Work) · [Health and recovery](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Health-and-Recovery)

Choose with `!role prospector` when the town has capacity; use `!roles` to check. Inspect your saved progress with `!level prospector`.

## Capacity and workplaces

The town has **0 base slots** for this profession before completed buildings contribute.

- [Prospector Hut](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-Prospector-Hut) adds 3 slots at level 1 and 1 for each further building level.

Compatible stations: [Prospector Hut](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-Prospector-Hut). Use `!station` to choose among the completed options in your town.

A matching replenishment station must be completed before this profession can perform its work. Community events can change its work rate.

## Profession-level scaling

These values are before research, station and event bonuses. “Per further level” means each profession level after 1, not each building level. Whole-number output is rounded down after its accumulated fractional growth.

| Statistic | Level 1 | Per further level |
| --- | ---: | ---: |
| Health contribution | Shared 100 HP base, counted once | +0.5 HP to shared maximum |
| Action output | 1 | +0.25 |
| Action interval | 1 seconds | −0 seconds; minimum 0.1 seconds |
| Passive regeneration | 0.1% of maximum HP/second | Scales with shared maximum health |
| Profession regeneration bonus | 0 HP/second | +0 HP/second |

Action output means the resource quantity, construction work, damage or healing appropriate to this profession. Replenishing professions also need valid sites and follow their work cycles; output is not a guarantee of immediate new deposits every second.

At profession level 100, this profession contributes **49.5 HP** to your maximum, added to the shared 100 HP base and the contributions from every other profession. Fractions are rounded down after adding all contributions; changing jobs keeps these gains. Player profession levels can reach 1,000; ordinary recruits stay at 1. Changing professions preserves the saved levels of other jobs.
