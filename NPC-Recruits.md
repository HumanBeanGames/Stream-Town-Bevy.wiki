# NPC recruits

NPC recruits are town-controlled citizens used to fill gaps in the workforce. The Ruler or staff can use `!recruit <role> [amount]`. Recruitment requires free recruit capacity and free slots in that profession; a request can be limited to the space actually available.

The default town has **5 recruit spaces**. Each completed House adds **one** more. Levelling a House does not add extra recruit spaces; its level bonus improves gathering speed instead. Viewer citizens do not consume this housing allowance.

## Managing recruits

| Command | Purpose |
| --- | --- |
| `!recruits` | Count the recruits |
| `!rid` | List recruit numbers |
| `!rinfo <id>` | Inspect a recruit |
| `!rrole <id> <role>` | Reassign a recruit, subject to role capacity |
| `!rdismiss <id>` | Dismiss a recruit |
| `!population` | View the town's roles, with P for players and R for recruits |

Recruits stay at **profession level 1** and do not retain profession XP. They share ordinary role slots with players, and ordinary recruits contribute to monster-wave population scaling. They cannot be assigned Ruler.

## Guardhouse defenders

A completed Guardhouse provides one free, permanent Defender tied to that building. It does not consume recruit capacity or a normal Defender slot, and is omitted from the recruit-management count and wave-size scaling. It prioritises enemies near its own Guardhouse. The building itself does not shoot arrows.

The guard has half the maximum health of an ordinary Defender with the same profession history. If the Guardhouse is removed or destroyed, its dedicated defender is removed too. Guardhouse deaths have a separate announcement category, off by default; the broader NPC-death filter must also be enabled to announce them.

See [Guardhouse](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-Guardhouse), [House](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-House), and [Chat and Announcements](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Chat-and-Announcements).
