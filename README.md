# Mini map

A tilted, GTA-style mini map for the home screen of an Android car head unit. This repository holds its updates: the launcher
looks here for a newer map and downloads it by itself.

## The set

| Part | Where |
| --- | --- |
| Launcher | [cx9-launcher](https://github.com/noon00n/cx9-launcher), not public yet |
| Mini map | Here. The launcher gets it by itself. |
| Startup animation | [Vice City Star.zip](Vice%20City%20Star.zip), for head units that can import one, 1280 x 720 pixels. Keep the original to go back. |

## What it does

- Follows the head unit's GPS, with streets, buildings, water and parks, also offline once the streets are saved.
- Draws a pink line to the next turn while Google Maps gives directions on the head unit, with the turn, distance and street on a card.
- Counts down the last tenth of a mile in feet.
- Marks the destination with a pink pin, and saved places with grey buildings.
- Runs at up to 60 frames a second.

Google Maps doesn't share its route, so the map works out the pink line from the saved streets. At unusual junctions the line can be
wrong or missing. Always follow the road signs and Google Maps itself.

## Updating

The launcher (1.5.0 or later) checks for a new map every six hours, or when you tap **UPDATE** on its MAP page. The new map takes
over once the car is parked without directions. If it fails, the launcher goes back to the one before it. Saved places, streets and
settings stay on the head unit and aren't changed.

| File | What it is |
| --- | --- |
| `latest.properties` | The number of the newest map |
| `Vice City Star.zip` | The startup animation. The launcher doesn't use it. |
| `map-N.jar` | Map version N, signed with the launcher's key. The launcher refuses any other signature. |

Version 1 is built into the launcher, so it has no file here. The map's files hold only its program: no streets, places or drives. The
launcher only downloads from here and never uploads anything.

## Bug fixes

### Map 2

- No fixes. The first update that comes from here, to try out updating.

### Map 1 (built into launcher 1.5.0)

- The pink line no longer picks a turn when another way fits about as well. It used to turn a street too early.
- The card names the street that the line turns onto, instead of one further on.
- The line no longer points the wrong way after a corner, when the GPS was still catching up.
- The line stays until the turn is passed or missed, instead of changing right before it.
- The line shows the way to the destination when Google Maps only names a turn at the last moment.
- The distance counts down smoothly instead of jumping.
- The line stops at the destination's pin.

### Found a bug?

[Open an issue](https://github.com/noon00n/cx9-map/issues) with the map's number from the MAP page and what the line and the card
showed. Please leave out addresses and anything else that shows where you live.

## Contributors

- [Claude Code](https://claude.com/claude-code)

## Map data

Streets from [OpenFreeMap](https://openfreemap.org), © [OpenMapTiles](https://www.openmaptiles.org/), data from
[OpenStreetMap](https://www.openstreetmap.org/copyright). This project isn't connected to Google or to the makers of GTA.
