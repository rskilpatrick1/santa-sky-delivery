# Santa's Sky Delivery

A 3D Christmas game for kids. Fly Santa's sleigh over a snowy village, catch the glowing
presents floating in the sky, and drop each one down the chimney of the house with the
matching color lights. There's no way to lose.

**Play it:** https://rskilpatrick1.github.io/santa-sky-delivery/

## Levels

1. **Snowy Village:** five houses, presents float in place.
2. **Windy Hills:** seven houses on rolling hills, and the presents drift slowly on the wind.
3. **Rooftop Town:** a clock tower, steeples and turrets too tall to fly over. Bumping one
   bounces the sleigh off like a ball off a wall, with a "boing" (no crash), and the compass arrow points around
   any tower in the way. A tower between the camera and Santa fades see-through.
4. **Snowstorm Night:** thick fog hides the presents. Rudolph's glowing nose "finds" any
   present in front of him (or very close). A found present shines a light column through
   the fog, and the arrow only points to presents he has found. While there's nothing to
   follow, his red nose blinks in the compass. After 8 seconds of searching, Rudolph sniffs
   out the nearest present, so nobody gets stuck.
5. **North Pole (the finale):** Santa's workshop, the candy-striped North Pole, and
   northern lights. Seven elves toss the presents up and catch them again, so you catch
   each one in the air (the arrow points to the top of the toss). Elves cheer once you have
   their present. Deliver them all to the elf cottages for a fireworks show and "The End."

Finishing a level unlocks the next one. The game remembers the furthest level reached and
the best time on each level. On the title and win screens, press a number key to pick any
level you've reached.

## How to play

| Key | What it does |
| :-- | :-- |
| Left / Right arrows (or A / D) | Steer |
| Up / Down arrows (or W / S) | Fly higher or lower |
| Space | Drop a present down the chimney you're over |
| N | Music on or off |
| M | All sound on or off |

The music and sound switches are also buttons in the top-right corner, and the game
remembers them.

## Sound

Everything is synthesized in the browser, with no audio files:

- **Music:** three public-domain carols played on a music-box bell with a bass line and sleigh
  bells: Jingle Bells, Deck the Halls, and We Wish You a Merry Christmas.
- **Effects:** a chime when you catch a present, a ding when "Press SPACE" appears, a
  whistle and chimney thump on delivery, a gentle "oops" for the wrong house, a fanfare at
  the end, and soft wind.

Melodies are written as text, like `B4:1.5` for the note B held 1.5 beats. When the page
loads, the code checks that every bar adds up and warns in the browser console if one
doesn't.

The arrow at the bottom of the screen points to the nearest present you still need, or to
a house you're carrying a present for. A light beam rises from a house when you're
carrying its present, and the sleigh slows down as you get close so there's time to press
Space.

## Running it

It's a single file, `index.html`, that loads Three.js from a CDN, so it needs an internet
connection. Double-clicking it works. To match how it will run on the web, serve it
instead:

```
python -m http.server 8798 --directory santa-sleigh
```

Then open http://localhost:8798. In the Claude app this is the `santa` preview config.

## How the code is organized

The file is split into labeled sections: Settings, Three.js setup, Building blocks, Sky and
ground, Models, Level building, Game state, Flying, Presents, Sparkles, Camera, HUD,
Keyboard, Main loop.

- **Tuning:** every number that changes the feel (speed, turn rate, pickup distance) is in
  Settings at the top.
- **Adding a level:** add an object to `LEVELS` with its houses, presents, hills, wind and
  drift. The comment above `LEVELS` explains each field. Heights are measured above the
  ground, and the sleigh's lowest height (`floorAt`) keeps it above both the ground and
  every chimney automatically.
- **Testing:** `update(dt)` advances the game without drawing, so a test can call
  `update(1/60)` in a loop to play the game at high speed.
