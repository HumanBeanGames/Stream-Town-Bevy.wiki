# Frequently asked questions

## I joined, but nothing is moving

Normal streaming gameplay waits until Twitch confirms the stream is publicly live. If the town is active, check your profession, available targets, health and stockpile space with `!role`, `!station`, `!target`, `!health` and `!townstats`.

## Why can I not choose a role?

Its supporting buildings may not exist yet, or all role slots may be occupied. Players and ordinary recruits share capacity. `!roles` lists currently available choices. Ruler requires an election.

## Does changing jobs remove health earned in other professions?

No. Maximum health is the base plus health earned from every profession's saved levels. Combat professions usually contribute health faster, but all contributions remain when you change jobs. See [Health and Recovery](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Health-and-Recovery) for the formula and rounding examples.

## Why does another building cost more?

Most types charge more for each existing copy, including starter-template buildings. The increase is linear and varies by type. Use `!cost` and see [Building Levels and Costs](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-Levels-and-Costs).

## We researched a higher level, so why is my building still level 1?

Research raises the allowed maximum. `!upgrade <BuildingName> <BID>` pays for actual levels, and Builders must finish the work.

## Does a higher-level House let us recruit more NPCs?

Each House adds one recruit space. Its later levels improve the town's gathering rate and the House's health, not its bed count.

## Why is a selling quest negative?

Purchases subtract from the matching selling objective, including purchases made during the ballot that selected it. Reselling bought stock first cancels this debt. See [Trading](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Trading).

## Why did that monster not give us Gold or quest credit?

A citizen must receive the kill credit. Tower and Fortify arrows protect the town but do not award monster Gold or kill-objective progress.

## Will changing professions erase my progress?

No. Each profession has its own saved progress. Death recovery is different: automatic respawn, self-revival and revival by a Priest or Paladin all halve every profession's level (rounded down, minimum 1) and clear its XP.

## How do I find a building number?

Use `!bid <BuildingName>`, then copy one of its numbers into `!info <BuildingName> <BID>`. Each type has its own numbers.

## Is Stone different from Ore?

No. Both names address the Ore resource in commands.

## Where are the advanced commands?

Type `!help`, or open the [full Command Reference](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Command-Reference). See [Getting Started](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Getting-Started) for the shortest introduction.
