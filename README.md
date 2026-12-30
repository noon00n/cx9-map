# LARP Launcher

A home screen with an 80s Miami look for Android car head units, with a tilted, GTA-style mini map and a matching boot animation.
Made for one car and usable in others.

| Part | Where |
| --- | --- |
| **Launcher** | [Car-Launcher.apk](https://github.com/noon00n/larp-launcher/raw/main/launcher/Car-Launcher.apk) |
| **Mini map** | Built into the launcher, which gets newer versions from here by itself |
| **Boot animation** | [Vice City Star.zip](https://github.com/noon00n/larp-launcher/raw/main/boot-animation/Vice%20City%20Star.zip), optional |

## What it does

**Launcher**

- Starts directions to your saved places, by tapping or by voice typing.
- Shows and controls whatever music app is playing.
- Opens your apps from a page that you can rearrange, and from a sidebar with your own names and icons.
- Plays a short animation when it starts, with your car's name if you give it one.

**Mini map**

- Follows the head unit's GPS, with streets, buildings, water and parks, also offline once the streets are saved.
- Draws a pink line to the next turn while Google Maps gives directions on the head unit, with the turn, distance and street on a card.
- Counts down the last tenth of a mile in feet.
- Marks the destination with a pink pin, and saved places with grey buildings.
- Runs at up to 60 frames a second.

Google Maps doesn't share its route, so the map works out the pink line from the saved streets. At unusual junctions the line can be
wrong or missing. Always follow the road signs and Google Maps itself.

## What you need

- A head unit with Android 8 or later and a wide screen. It was only tried on one head unit, with Android 10 and 1280 x 720 pixels.
- Google Maps for directions, and an internet connection now and then for streets and updates.

## Install

1. Download [Car-Launcher.apk](https://github.com/noon00n/larp-launcher/raw/main/launcher/Car-Launcher.apk) on the head unit and open it.
   Android asks you to allow installing from there.
2. Open **Car Launcher**. The **SETUP** tab opens by itself and lists each step, with a tick when it's done. You can skip any of them.
3. The switches on the car page are off at first. Leave **Amp and factory clock** off unless you have the same car and cable.

Correcting where taps land and ADB over Wi-Fi are for the head unit that this was made for. Leave both off on any other.
ADB over Wi-Fi lets others on the same network try to connect to the head unit.

### Boot animation (optional)

This one plays while Android itself starts, before the launcher does. It needs a head unit whose maker offers a way to import boot
animations, often behind a password. It has 1280 x 720 pixels. Keep the original, so that you can go back. Skip this if your head unit
has no such app.

## Updating

- **Launcher:** on the DEBUG page, next to the launcher's version, tap **UPDATE** to look for a newer one, and again to install it.
  Android asks each time. The launcher also looks every six hours, but only downloads after your tap.
- **Mini map:** it updates by itself, or when you tap **UPDATE** on the MAP page. The new map takes over once the car is parked without
  directions. If it fails, the launcher goes back to the one before it.

To stop looking by itself, turn off **Automatic updates** on the DEBUG page.

Places, streets and settings stay on the head unit. The launcher refuses files that aren't signed with its own key.

| File | What it is |
| --- | --- |
| `launcher/Car-Launcher.apk`, `launcher/latest.properties` | The newest launcher, its number and its checksum |
| `map-N.jar`, `latest.properties` | Map version N, and the number of the newest one |
| `boot-animation/` | The boot animation. The launcher doesn't use it. |

## Privacy

Your places, settings and streets stay on the head unit, and nothing about you or your car is sent to this project. The launcher only
downloads: updates from here, and streets from OpenFreeMap when you ask for them. Looking up a place's address goes through Android's
own lookup, and directions through Google Maps.

## Bug fixes

### Launcher 1.6.0

- Taps on the scrolled DEBUG and SETUP pages hit what is under the finger again. They used to hit another row.

### Launcher 1.5.9

- The build number only shows after a tap on the version, on the DEBUG page.

### Launcher 1.5.8

- The first public version.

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

[Open an issue](https://github.com/noon00n/larp-launcher/issues) with the launcher's version, the map's number from the MAP page, your head
unit's Android version and what happened. Please leave out addresses and anything else that shows where you live.

## Contributors

- [Claude Code](https://claude.com/claude-code)

## Credits

Streets from [OpenFreeMap](https://openfreemap.org), © [OpenMapTiles](https://www.openmaptiles.org/), data from
[OpenStreetMap](https://www.openstreetmap.org/copyright). This project isn't connected to Google, any car maker or the makers of GTA.
