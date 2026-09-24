# Rulership and voting

The Ruler is elected by the town and receives extra town-management commands. Ruler is a special profession; you cannot appoint yourself with `!role ruler` or recruit an NPC Ruler.

## Ballot commands

| Vote | Command |
| --- | --- |
| Technology | `!vote 1`, `!vote 2`, `!vote 3` |
| New Ruler | `!vote <playername>` |
| Keep current Ruler | `!vote yes` / `!vote no` |
| Community event | `!vote yes` / `!vote no` |

You must join first and get one vote per ballot. Plain `yes` or `no` messages are not votes. Read the current ballot before choosing; public votes can queue behind another governance vote.

## Ruler elections

New towns schedule an initial election after 30 seconds. Ruler ballots have a two-minute voting timer and wait for participation. Candidates must be living citizens. The highest vote total wins; a tie between candidates favours the candidate first entered into that ballot.

After an election, the town schedules a keep-ruler vote on a one-hour cycle. A tied keep-ruler vote keeps the current Ruler. A successful vote to replace them begins a new election. `!resign` gives up the role and begins the replacement process. The former Ruler returns to their previous profession.

The broadcaster or a moderator can start an election with `!rulervote`. Being Ruler alone does not grant that command.

## Ruler responsibilities

The Ruler can buy and sell town supplies, recruit and manage NPCs, remove buildings other than the Town Hall, change building light colours, direct the camera and force a save. Staff also have several town-management permissions; the full [Command Reference](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Command-Reference) distinguishes them.

Construction and paid upgrades are not exclusive to the Ruler. Coordinate shared spending so that a large project does not consume the Food needed for revival or the materials needed by another builder.
