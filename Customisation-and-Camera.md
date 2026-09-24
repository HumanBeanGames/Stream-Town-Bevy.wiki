# Customisation and camera

Your Twitch citizen can have its own appearance and night-light colour. Appearance choices use the numbers shown in the game, starting at 1.

| Command | Changes |
| --- | --- |
| `!hair <number>` | Hair style |
| `!facialhair <number>` | Facial hair |
| `!eyes <number>` | Eye style |
| `!body <number>` | Body choice |
| `!haircolor <number>` | Hair colour |
| `!eyecolor <number>` | Eye colour |
| `!namecolor <name or #RRGGBB>` | Name colour |
| `!light <name or #RRGGBB>` | Citizen's night-light colour |

Named light colours include red, orange, yellow, green, cyan, blue, purple, pink, white and warmwhite. Colour aliases using `colour` also work where listed in the [Command Reference](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Command-Reference).

## Finding people and buildings

`!ping` briefly marks your citizen. `!bid <BuildingName>` marks instances with their numbers. During an automatic camera shot, `!follow me` or `!follow <username>` follows a living citizen. `!focus <BuildingName> <BID>` can focus a building during automatic direction or while you are placing a building; the focus lasts 15 seconds.

The Ruler or an operator can direct the shared broadcast camera with `!cam up`, `!cam down`, `!cam left`, `!cam right`, `!cam in` and `!cam out`. `!cam home` restores the town view.

## Automatic camera and timelapse

The town view adjusts to the buildings rather than staying centered on the Town Hall.
A small settlement gets a closer view; a larger one gets enough room to fit, including
roofs and some surrounding ground. Growing to one side moves the center with the town.
`!cam home` returns to the main settlement's current frame.

Buildings whose edges are within 12 fine units form connected **islands**. Roads and
streetlights do not connect islands. The Town Hall's island is the main view; separate
outposts with at least two buildings, excluding walls and gates, also get a turn during
automatic direction. The camera moves smoothly between frames. Views update as buildings
are added or removed, and manual camera commands still take priority.

After 30 seconds without an acknowledged ordinary command, the camera can enter automatic direction. Votes do not interrupt it. Damage can direct attention to a threatened citizen or building. Ordinary commands can return the camera home, so the view may change when somebody else interacts. Starting a building preview keeps the current view in place, and automatic direction pauses while anyone is placing a building.

The host can enable town timelapses in Settings. The default interval is one hour; Dynamic mode brings the next capture forward by ten minutes for each validly confirmed build.

Pets may be assigned automatically through supported rewards or eligibility, but `!pets`, `!pet` and `!givepet` do not currently provide manual pet selection. `!praise` is also not implemented.
