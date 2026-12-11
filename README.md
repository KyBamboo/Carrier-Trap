# 🛬 Carrier Trap

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Fly the ball, catch the three-wire.**
A 3D carrier-landing game in one HTML file: a moving, angled deck, a working lens, four arresting wires, and an LSO who grades every pass.

![Cockpit view at 0.11 nm: the HUD flight path marker on the landing area, ball centred on the lens repeater, AoA indexer on-speed](docs/cockpit.png)

## Quick start

**[▶ Play in your browser](https://kybamboo.github.io/Carrier-Trap/)**, or play offline:

1. Download **`index.html`**. Rename it if you like, for example to `Carrier_Trap.html`.
2. Open it in Chrome, Edge or Firefox on a desktop or laptop.
3. Click **Watch a demo pass** to see one flown, then **Fly**.

You don't install anything and you don't need internet. It's one self-contained file that makes no network requests, so it works offline and on locked-down machines. You need a keyboard or a gamepad; there are no touch controls.

## How it plays

You start in the groove at 0.9 nm, on-speed and on glideslope, with a ship that won't hold still. The carrier steams at 25 kt into a 5 kt wind, so there's 30 kt over the deck. The landing area is angled 9° to port, so the centreline keeps sliding right the whole way down. Keep the ball centred, hold on-speed, keep correcting for lineup, and fly it into the deck without flaring.

- **The lens.** An IFLOLS on the port sponson: amber ball, green datum, red low cells and flashing wave-off lights. The glideslope is space-stabilised at 3.5° and aimed so the hook lands between the 2- and 3-wire.
- **The jet.** On-speed is 8.1° AoA at about 134 kt and 650 fpm down. There's engine spool lag, so power calls are urgent. The fly-by-wire holds attitude when you let go of the stick. **Auto-throttle (ATC)** can hold on-speed for you.
- **The ship.** The airwake ("burble") pulls you down just aft of the ramp. In moderate and rough seas there are gusts and the deck pitches and heaves.
- **The wires.** Four cross-deck pendants with a 340 ft runout. Miss them and it's a **bolter**: you're already at MIL, so rotate and fly away.
- **The LSO.** Voice calls ("Power", "Right for lineup", "You're high", "Wave off, wave off!"), the ball call and the "Roger ball" reply. Unsafe passes get waved off. Landing after a wave-off is a Cut.

![LSO platform view of the jet at the ramp, gear and hook down](docs/lso.png)

![Arrested landing: hook in the wire, the cross-deck pendant pulled into a V, tyre marks on the deck](docs/trap.png)

## The LSO debrief

Every pass gets a grade, a wire, and a comment in LSO shorthand, like `(LO)X  LULIC  #3`. You also get glideslope and lineup traces split into the four groove segments, X, IM, IC and AR (start, middle, in close, at the ramp). Then touchdown sink rate, groove time, hook-over-ramp clearance, and arrestment g and runout.

![LSO debrief for a perfect 3-wire pass: grade, ball and lineup traces by groove segment, and touchdown statistics](docs/debrief.png)

| Grade | Meaning | Points |
|---|---|---|
| <u>OK</u> | Perfect pass | 5 |
| OK | Reasonable deviations, good corrections | 4 |
| (OK) | Fair | 3 |
| B | Bolter | 2.5 |
| — | No grade | 2 |
| WO | Wave-off | 1 |
| C | Cut: unsafe | 0 |

Passes go on the **greenie board**, with your landing grade, boarding rate and 3-wire count.

## Setup options

| Option | Choices |
|---|---|
| Time | Day · Dusk · Night (edge and centreline lights, the drop line, the moon on the water) |
| Sea state | Calm · Moderate · Rough |
| Start | In the groove (0.9 nm) · Straight-in from 3 nm · Abeam at 600 ft for a Case I 180° turn |
| Throttle | Manual · Auto (ATC) |
| Aids | Lens repeater · ICLS needles · Auto-MIL and bolter rotate |
| Sound | Effects · LSO voice |

![Night approach from the cockpit: landing-area edge and centreline lights, the drop line down the stern, the lens on the port side](docs/night.png)

## Controls

| Key | Does |
|---|---|
| W / S or ↑ / ↓ | Pitch (stick forward = nose down) |
| A / D or ← / → | Roll |
| Q / E | Rudder |
| Shift | Fine control (hold) |
| R / F, mouse wheel, PgUp / PgDn | Throttle |
| T | Auto-throttle on/off |
| B | Call the ball |
| H / G | Hook / gear |
| C, 1, 2, 3 | Views: cycle · cockpit · chase (drag to orbit) · LSO platform |
| Mouse drag, Space | Look around the cockpit · padlock the ship (hold) |
| Esc or P / N | Pause / restart the pass |
| M | Sound on/off |

**Gamepad:** left stick is the stick, triggers are the throttle. A calls the ball, B is the hook, X changes view, Y is ATC, Start pauses.

## Good to know

- **Sound:** browsers only allow audio after you interact with the page, so the engine and LSO start when you click Fly or the demo. The LSO voice uses your system's speech engine, so it sounds different on Windows, macOS and Linux. **M** mutes everything.
- **Your board and settings** are saved in the browser on your machine. Some embedded preview windows block saving and gamepads. The game still runs there, but open the file directly for the full experience.
- **Built with** a trimmed copy of [three.js](https://threejs.org) inside the file. Everything else is generated in code: the carrier, the jet, the ocean, the sky, the wake, the deck markings and the sounds.

## Accuracy

This is a game. The numbers are chosen to make the approach feel right: a generic carrier fighter on a large-deck, angled-deck carrier. They are not NATOPS values, and the game is not a training device. The ship, its hull number and the side numbers are fictional.

## Credits and license

Created by **Kyle Tucker**.

Released under the [MIT License](LICENSE). You're free to use, copy, change and share it, as long as the copyright notice stays with it. Includes three.js, © Three.js Authors, MIT.
