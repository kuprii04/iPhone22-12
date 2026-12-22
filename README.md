# Prank Pack 🎁

Five offline, single-file joke "prize" mini-games for friends. No backend, no
network calls, no analytics — everything runs in the browser and nothing is
stored or sent.

## How to play
- Open **`prank-pack.html`** for the menu, then pick one of the five pranks.
- Or open any single game file on its own:
  - `iphone-spin-drop.html` — spin the wheel
  - `iphone-tap-unlock.html` — tap to break the seal
  - `iphone-slot-match.html` — 3-reel slot
  - `iphone-bubble-pop.html` — pop bubbles
  - `iphone-card-flip.html` — pick 1 of 3 cards

## How it works
You "win", enter a name and an address (typed, or a pin on a pretend map), see a
delivery screen — and 8 seconds later it reveals itself: **"HAHA it was a prank!"**
The name/address are only used for the on-screen text and are wiped on Reset.

## Your own photo
Each game has `const prizeImg = '';` near the top of its script. Put your own
image file next to the HTML and set its name there (e.g. `'phone.png'`) to use it
instead of the drawn phone.
