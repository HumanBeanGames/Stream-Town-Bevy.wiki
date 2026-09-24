# Necromancer

A ranged magic combat profession provided by the Necromancer Tower. It attacks enemies; do not assume the name grants controllable summons.

[All roles](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Roles) · [Workplaces](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Roles-and-Work) · [Health and recovery](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Health-and-Recovery)

Choose with `!role necromancer` when the town has capacity; use `!roles` to check. Inspect your saved progress with `!level necromancer`.

## Capacity and workplaces

The town has **0 base slots** for this profession before completed buildings contribute.

- [Necromancer Tower](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-Necromancer-Tower) adds 1 slots at level 1 and 1 for each further building level.

Compatible stations: [Guardhouse](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-Guardhouse), [Tower](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-Tower), [Town Hall](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-Town-Hall). Use `!station` to choose among the completed options in your town.

## Profession-level scaling

These values are before research, station and event bonuses. “Per further level” means each profession level after 1, not each building level. Whole-number output is rounded down after its accumulated fractional growth.

| Statistic | Level 1 | Per further level |
| --- | ---: | ---: |
| Health contribution | Shared 100 HP base, counted once | +1 HP to shared maximum |
| Action output | 5 | +0.58 |
| Action interval | 1 seconds | −0.005 seconds; minimum 0.1 seconds |
| Passive regeneration | 0.1% of maximum HP/second | Scales with shared maximum health |
| Profession regeneration bonus | 0 HP/second | +0.001 HP/second |

Action output means the resource quantity, construction work, damage or healing appropriate to this profession. Replenishing professions also need valid sites and follow their work cycles; output is not a guarantee of immediate new deposits every second.

At profession level 100, this profession contributes **99 HP** to your maximum, added to the shared 100 HP base and the contributions from every other profession. Fractions are rounded down after adding all contributions; changing jobs keeps these gains. Player profession levels can reach 1,000; ordinary recruits stay at 1. Changing professions preserves the saved levels of other jobs.

## Research

[Necromancer Tower and Necromancer](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Technology-Necromancer-Tower-and-Necromancer).
