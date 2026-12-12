# Idle Space Miner

The gold prompt for this test. Fire it once at any model and compare the result with the Opus 5.5 build in `opus-5.5/`.

```
Build an idle space mining game in the browser, one runnable HTML file, made for a phone held upright. A planet built from thousands of small 2D blocks hangs in space, and your single spaceship circles it, blasting and drilling it apart block by block with every weapon you have bolted onto its hull. Each weapon fires on its own cooldown, broken blocks become ore, and ore buys new weapons and upgrades for the ship until you crack the core and fly on to a tougher planet, with boss planets that fight back.

It should be deeply satisfying to watch even when you do nothing: crunchy hits, flying debris, big numbers going up, a ship that visibly gets more fearsome, and progress that keeps going while you are away. You decide the details: the weapons, the upgrades, the planets, the bosses and what extra keeps people coming back. Then play it like a first-time player, fix whatever is boring, ugly or confusing, and keep improving until you would proudly put it in a YouTube video.
```

## How the Opus 5.5 build was made

`opus-5.5/index.html` is the build by `claude-opus-5-5` on high effort. It started from the first prompt below, then got feedback: the planet must be a flat 2D world of blocks, not a 3D sphere; and it should be one spaceship carrying all the weapons, not a swarm of separate drones. The gold prompt above folds what we learned into one shot, so this build is the bar to match or beat.

```
Build an idle space mining game in the browser. One runnable HTML file. A 3D planet floats in the middle of the screen. Drills and lasers orbit it and fire on their own cooldowns, chipping off chunks that turn into ore. Spend ore on new tools and upgrades, every tool's cooldown bar fills on screen. Break the planet's core to clear the sector and fly to a tougher planet; every fifth sector is a boss planet that fights back. Big numbers, earnings while you're away, saved progress. Juicy hits, particles and sounds synthesized in code. Works on a phone in portrait with touch.
```

Open `opus-5.5/index.html` in a browser to run it.
