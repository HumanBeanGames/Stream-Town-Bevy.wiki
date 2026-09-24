# Roles and work

A profession determines your citizen's tasks and most current statistics. Maximum health combines health earned in **all professions**, so changing jobs keeps those contributions. `!roles` lists available professions with open spaces. Use `!role <name>` to change jobs and `!role` to inspect your current one.

## Choosing a profession

| Need | Useful professions |
| --- | --- |
| Wood and Ore | Logger and Miner |
| Food | Gatherer, Fisher and Farmer |
| New trees, ore and bushes | Forester, Prospector and Tender |
| Construction and repairs | Builder |
| Fighting | Defender, Soldier, Ranger, Wizard and Necromancer |
| Healing and revival | Priest and Paladin |
| Town leadership | Elected Ruler |

[The role directory](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Roles) gives the current numbers and supporting buildings for each profession. Blacksmith exists as a profession, but currently has no production action; do not expect it to manufacture equipment.

## Capacity and workplaces are different

**Role capacity** is the number of citizens allowed in a profession. Completed buildings add slots to the town total, and many gain further slots when levelled. Players and ordinary NPC recruits share those slots. `!population` distinguishes them as P (players) and R (recruits).

A **station** is a workplace your citizen uses to find targets and, where relevant, deposit resources. A building that unlocks jobs is not necessarily a station. The Town Hall supports many ordinary roles; a specialised station can put workers closer to their targets.

`!station` lists compatible stations, and `!station <id>` assigns one. `!target` displays the station's targets; `!target <id>` chooses a listed target. Use the numbers supplied by those commands, rather than guessing from a different building's BID list.

## Why a worker may wait

Workers need suitable targets, a route and room in the shared stockpile. Full storage can stop gathering. Depleted nearby resources can leave a station with no work. A low-health citizen may retreat. A destroyed workplace can also invalidate an assignment or remove a profession's capacity.

Check `!townstats`, `!health`, `!station` and `!target` before changing jobs. `!stuck` is available to recover a citizen whose position is blocked.

## Replenishing resources

Foresters use Nurseries to replenish trees; Prospectors use Prospector Huts to discover Ore; Tenders use Greenhouses to replenish berry bushes. These jobs need a matching completed station and usable nearby ground. They replenish the world, while Loggers, Miners and Gatherers collect from it. Community events can strongly favour one replenishing profession at the expense of the others.

See [Experience and Levels](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Experience-and-Levels) and [Community Events](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Community-Events).
