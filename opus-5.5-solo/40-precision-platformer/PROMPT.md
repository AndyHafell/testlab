# Precision Platformer

The gold prompt for this test. Fire it once at any model and compare the result with the Opus 5.5 build in `opus-5.5/`.

```
Build a hard 2D precision platformer in the browser, one runnable HTML file. You start with a double jump, an eight-direction dash and wall climbing, no tutorial, and are dropped straight into one brutal mountain climb made of connected screens full of spikes, crumbling blocks, moving platforms and crystals that refill your dash. Death is instant and so is the respawn, so every screen becomes a puzzle you solve by failing fast, with a death counter and a timer to brag about.

It should look like a gorgeous modern pixel-art game, not a cartoon or a prototype: atmosphere, lighting, weather, parallax and a soundtrack that makes you want to keep climbing. Controls must feel tight and comfortable on a keyboard with both hands, and it must be hard but always fair. You decide the details: the level design, the art, the music and what extra makes it memorable. Then play it like a first-time player, fix whatever is cheap, ugly, unfair or confusing, and keep improving until you would proudly put it in a YouTube video.
```

## How the Opus 5.5 build was made

`opus-5.5/index.html` is the build by `claude-opus-5-5` on high effort. It started from the first prompt below, then got feedback: a little too hard, and X is an awkward dash key when you play with both hands on the keyboard. The gold prompt above folds what we learned into one shot, so this build is the bar to match or beat.

```
Build a hard 2D precision platformer in the browser. One runnable HTML file. Gorgeous pixel art, not cartoon: a mountain at night with snow, parallax layers, glowing crystals, wind and lighting. You start with a double jump, an 8-direction dash and wall climbing, no tutorial. One brutal map of 10 connected screens: spikes, crumbling blocks, moving platforms, dash crystals that refill your dash. Tight controls with coyote time and jump buffering. Instant respawn at the screen start, a death counter and a timer. Screen shake, hair or scarf that shows when your dash is used, and a chiptune soundtrack and sounds synthesized in code.
```

Open `opus-5.5/index.html` in a browser to run it.
