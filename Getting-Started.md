# Getting started

Your goal is to help the community build a productive town and keep its **Town Hall alive**. Everyone shares the same resources, buildings and research. You control one citizen through Twitch chat; your citizen travels and performs work automatically.

## 1. Join the town

Open the stream's Twitch chat and type:

```
!join
```

The bot confirms your citizen. Use `!ping` to briefly mark them on screen. Gameplay begins once the stream is publicly live, so commands can appear to wait while the host is still setting up.

## 2. Choose useful work

Type `!roles` to see jobs that currently have room, then choose one:

```
!role logger
```

Loggers collect Wood, Miners collect Ore, Gatherers collect Food, Builders construct and repair, and Defenders fight monsters. Pick a job the town needs. Some jobs need their supporting building before they have any slots.

Use `!role` to check your current job. You can switch jobs later; each profession keeps its own level and XP. Your citizen will find work automatically. If you want a particular workplace, type `!station` and then `!station <id>` using a number from the reply.

## 3. Vote on the town's direction

Watch for the ballot on screen and the bot's announcement:

| Ballot | What to type |
| --- | --- |
| Research choice | `!vote 1`, `!vote 2` or `!vote 3` |
| New Ruler | `!vote <playername>` |
| Keep the current Ruler | `!vote yes` or `!vote no` |
| Community event proposal | `!vote yes` or `!vote no` |

Join first, and choose carefully: you get one vote in each ballot. Winning a research vote starts a **shared quest**; the benefit unlocks after the town completes its objectives.

## 4. Keep an eye on your town

`!health` shows your health, `!experience` shows your current profession's progress, and `!townstats` shows town information and resources. `!population` shows which jobs players and NPC recruits are doing.

A new town starts with **Fortify**: the Town Hall shoots arrows while the town gets established. It stays active until a vote replaces it. Every event locks switches for an hour after it starts. Build an economy and lasting defences; monsters still arrive during Fortify.

## Where to go next

Type **`!help`** for the complete list, or open the **[full Command Reference](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Command-Reference)** directly. It covers building, upgrades, trading, appearance, camera commands and staff permissions.

For a first session, [Roles and Work](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Roles-and-Work), [Health and Recovery](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Health-and-Recovery), and [Technology](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Technology) explain the most useful next steps. You can help immediately by joining, choosing a job and voting; you do not need to memorise every command.
