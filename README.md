# Doodle Dex

A small creature collecting game that runs in your browser. Every creature started as a sticky note doodle that I redrew in Adobe Fresco.

**[Play the demo](https://damonsea.github.io/doodle-dex/)**

![The meadow](screenshots/meadow.png)

## About

You wake up outside your cabin, your house key is missing, and the meadow down the road is full of strange little creatures. Walk around, search the tall grass, fish in the pond and fill up your Dex. Every creature has its own personality, and some of them won't let you catch them until you beat them at their own game.

This is version 1.0, a demo. It has five creatures to catch, three areas to explore and a handful of jobs from the shopkeeper. The rest of the creatures are in the code and show up in your Dex as "Coming in the full game."

## What's in the demo

- Three areas to walk around in. Your cabin, the shopkeeper's stand and the meadow with the pond.
- Five creatures to catch, each with their own encounter.
- Boogie challenges you to a dance battle.
- Planthony hides in a bush and shuffles it around with the others.
- Squanch has to be fed until he's too full to run.
- Dribble hops across lily pads in the pond, and you have to keep up.
- Fishing. You can catch Dribble, and a lot of junk.
- Missions from the shopkeeper that reward orbs and items.
- Penny, who sits by the campfire and roasts marshmallows with you once you find a stick.
- A cozy cabin interior with a locked chest.
- A sticker book where you can decorate a page with the creatures you've caught.
- Music and sound effects, all made in code with the Web Audio API.
- Saves automatically in your browser.

| | |
|---|---|
| ![Dance battle](screenshots/dance-battle.png) | ![Bush Shuffle](screenshots/bush-shuffle.png) |
| ![Snack Attack](screenshots/snack-attack.png) | ![Collection](screenshots/collection.png) |

## Controls

The game works with a keyboard, a mouse, a touchscreen or a PS5 controller.

| Action | Keyboard | Touch or mouse | PS5 controller |
|---|---|---|---|
| Walk | Arrow keys or WASD | Tap where you want to go | Left stick or D-pad |
| Talk, read, sit | Walk into it | Tap it | Cross |
| Throw an orb | Space | Throw button | Cross |
| Fish | F or Space | Fishing Rod button | Square |
| Run away | | Run away button | Circle |
| Switch tabs | | Tabs at the top | L1 and R1 |

The sticker book has its own cursor on controller. Move it with the left stick, hold Cross to drag a sticker, and use the right stick to spin and resize.

## Running it yourself

There's nothing to install. Download or clone the repo and open `index.html` in a browser. Keep the `art` folder next to it so the creatures show up.

```
git clone https://github.com/DamonSea/doodle-dex.git
cd doodle-dex
open index.html
```

## How it's built

The whole game is one HTML file with plain JavaScript and CSS. There's no framework and no build step. The overworld is drawn on a canvas, the icons are hand made SVGs, and the music and sound effects are synthesized live. Controller support uses the browser's Gamepad API, and your progress is saved to localStorage.

## Credits

Creature designs and art by Damon Seas. The game was built with Claude.

## License

The code is released under the MIT License. The creature art in the `art` folder belongs to Damon Seas and is not covered by that license, so please don't reuse it without asking. See [LICENSE](LICENSE) for details.
