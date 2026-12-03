# Dodge Station

A 3v3 street dodgeball game against bots, in a single HTML file (three.js r128 from cdnjs, everything else inline).

## Play

Open `index.html` in a browser. It also works on phones with touch controls.
To host it, turn on GitHub Pages for this repository (Settings → Pages → Deploy from branch `main`, folder `/`).

## Controls

| Key | Action |
|---|---|
| Arrow keys | Move |
| A (hold) | Charge and throw |
| S | Catch |
| Y / Z | Dodge |
| X | Pass |
| D | Call a teammate (player ball) |
| F | Ball up (become the ball) |
| Space | Jump |
| C | Camera |
| M | Mute |
| Esc | Pause |

## Rules

- 3v3 against bots. Every player has 5 lives; two hits knock you out and cost one life, and you respawn instantly. Lose all 5 and you can only watch.
- Knock out the whole other team to win, or have more lives left after 3 minutes. A tie goes to sudden death.
- Each match randomly mixes 3–5 special ball types: Bomb, Sticky, Lob, Cage, Moon, Sniper, Multi.
- Six arenas: Downtown, Docks, Rooftop, Underpass, Schoolyard (halves: nobody crosses the center line), Beach.

## Points and classes

- +150 points for a win; −65 after every 5th loss; never below 0.
- Classes unlock with points and stay unlocked: Sprinter at 2,000, Baller at 4,000, Jumper at 6,000.

Progress is saved in the browser's localStorage.
