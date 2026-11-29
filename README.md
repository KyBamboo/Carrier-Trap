# 🛬 Carrier Trap

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Land a jet on an aircraft carrier. Call the ball, catch the three-wire, and see what the LSO thinks of your pass.**

![Your view on short final: the ship ahead, the HUD on the deck, the ball centred](docs/cockpit.png)

## Quick start

1. Download **`Carrier_Trap.html`**.
2. Open it in Chrome, Edge or Firefox on a computer.
3. Click **Watch a demo pass** to see a landing done right.
4. Click **Fly**.

Nothing to install and no internet needed. Use a keyboard or a gamepad.

## Your first landing

You start lined up behind the ship, already on the right path and speed. Your job is to keep it that way all the way to the deck.

1. **Call the ball.** When the lens box in the corner says **CALL THE BALL**, press **B**. The LSO answers "Roger ball."
2. **Keep the ball centred.** The lens on the left side of the deck has a row of green lights and an orange ball. Ball above the green lights: you're high, so ease off the throttle. Ball below: you're low, so add throttle. A **red** ball means add power *now*.
3. **Stay on speed.** Watch the light on the left of your view. An orange circle means you're on speed. A green **V** means you're slow: lower the nose a hair. A red **^** means you're fast: raise it a hair.
4. **Stay on the centreline.** The ship is moving away from you, and the deck is angled, so the stripe keeps drifting right. Keep nudging right.
5. **Don't flare.** Fly it straight into the deck. Your hook catches a wire and stops you in about 350 feet.

Miss every wire and you've **boltered**. You're already at full power, so pull up, go around and try again.

If you can't manage the throttle yet, switch **Throttle** to **Auto** in the menu (or press **T**) and just steer.

![The jet in the wire, stopped on deck](docs/trap.png)

## Listen to the LSO

The Landing Signal Officer is on the deck watching your approach and talking you down:

| Call | What to do |
|---|---|
| "You're low" / "Power" | Add throttle |
| "You're high" | Ease off the throttle |
| "Right for lineup" | Move right |
| "Come left" | Move left |
| "You're fast" / "You're slow" | Nose up a little / nose down a little |
| "Wave off, wave off!" | Full power, climb away. This isn't optional |

## Your grade

After every pass the LSO grades you, tells you which wire you caught, and shows how you flew it, with a line for each part of the approach.

![LSO debrief for a perfect 3-wire pass](docs/debrief.png)

| Grade | Meaning | Points |
|---|---|---|
| <u>OK</u> | Perfect pass | 5 |
| OK | Good pass | 4 |
| (OK) | Fair | 3 |
| B | Bolter | 2.5 |
| — | No grade | 2 |
| WO | Waved off | 1 |
| C | Cut: unsafe | 0 |

Every pass goes on your **greenie board**. Go for a row of green and the 3-wire every time.

The LSO's notes use shorthand. **LO** low, **H** high, **F** fast, **SLO** slow, **LUL**/**LUR** lined up left/right. Then where it happened: **X** at the start, **IM** in the middle, **IC** in close, **AR** at the ramp. `(LO)IC` means a little low in close; underlined means a lot.

## Make it harder

When you can catch the 3-wire in daylight, change the setup in the menu:

- **Night:** just the deck lights and the lens out of the darkness.
- **Rough seas:** the deck heaves up and down and the wind gusts.
- **Straight-in from 3 miles:** a longer approach to get stable.
- **Abeam:** start beside the ship and fly the 180° turn to line up yourself. Hold **Space** to keep your eyes on the ship.
- **Manual throttle and no helpers:** turn off the lens repeater and auto-throttle and fly it like the real thing.

![Night approach](docs/night.png)

## Controls

| Key | Does |
|---|---|
| W / S or ↑ / ↓ | Nose down / nose up |
| A / D or ← / → | Roll left / right |
| Q / E | Rudder |
| Shift (hold) | Finer control |
| R / F or mouse wheel | Throttle up / down |
| T | Auto-throttle on/off |
| B | Call the ball |
| H / G | Hook / gear |
| C or 1, 2, 3 | Cockpit, chase or LSO view |
| Mouse drag / Space | Look around / keep your eyes on the ship |
| Esc / N | Pause / restart the pass |
| M | Sound on/off |

**Gamepad:** left stick flies, triggers are the throttle. **A** calls the ball, **B** is the hook, **X** changes the view, **Y** is auto-throttle, **Start** pauses.

## Tips

- Small corrections, early. The jet holds whatever attitude you leave it in.
- Throttle changes take a second to spool up. Add power *before* you need it.
- Fly the ball, not the deck. If the ball is centred, you're going to catch a wire.
- Bad pass? Press **N** and go again.
- Sound starts when you click **Fly**. Turn it up: the LSO is worth hearing.

## Credits and license

Created by **Kyle Tucker**. Released under the [MIT License](LICENSE). Includes [three.js](https://threejs.org), also MIT; see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
