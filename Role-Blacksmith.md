# Blacksmith

A retained profession with no current production action. Its Forge has no normal research unlock. Choose another profession for productive work in the current game.

[All roles](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Roles) · [Workplaces](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Roles-and-Work) · [Health and recovery](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Health-and-Recovery)

Choose with `!role blacksmith` when the town has capacity; use `!roles` to check. Inspect your saved progress with `!level blacksmith`.

## Capacity and workplaces

The town has **0 base slots** for this profession before completed buildings contribute.

- [Forge](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-Forge) adds 1 slots at level 1 and 1 for each further building level.

No ordinary station is assigned to this profession.

## Profession-level scaling

These values are before research, station and event bonuses. “Per further level” means each profession level after 1, not each building level. Whole-number output is rounded down after its accumulated fractional growth.

| Statistic | Level 1 | Per further level |
| --- | ---: | ---: |
| Maximum health | 100 | +0.5% of base health |
| Natural regeneration | 0 HP/second | +0 HP/second |

At profession level 100, maximum health is **149** before any effective role-specific bonus. Player profession levels can reach 1,000; ordinary recruits stay at 1. Changing professions preserves the saved levels of other jobs.
