# Skate Rail

The gold prompt for this test. Fire it once at any model and compare the result with the Opus 5.5 build in `opus-5.5/`.

```
Build a 3D skateboarding game in the browser, one runnable HTML file. You start at the top of a long handrail running down a concrete staircase under a city bridge, with a small skate spot at the bottom. Drop in, lock into a grind, pop off into flips and spins, land it clean or bail hard, then keep the line going through the spot below. Tricks chain into combos and the score shows how good the run was.

It should look and feel as real as a browser can make it, like a modern skate game rather than a toy: a skater whose body moves like a skater, light and shadow on concrete, graffiti and grime, and a camera that makes every line look like a filmed clip. You decide the details: the tricks, the controls, the spot, the camera and what extra makes it fun to keep skating. Then play it like a first-time player, fix whatever is stiff, ugly or confusing, and keep improving until you would proudly put it in a YouTube video.
```

## How the Opus 5.5 build was made

`opus-5.5/index.html` is the build by `claude-opus-5-5` on high effort. It was one-shot from the first prompt below, with no feedback. The gold prompt above folds what we learned into one shot, so this build is the bar to match or beat.

```
Build a 3D skateboarding game in the browser. One runnable HTML file. The scene: under a city bridge, a long handrail runs down a concrete staircase into a small skate spot with a ledge, a quarter pipe and a few cones. You start at the top, rolling onto the rail. Grind it with different grinds, pop off, and do kickflips, heelflips and 180s in the air, landing clean or bailing. A score that counts trick combos. Make it look as real as the browser can: a proper 3D skater with animated body, real lighting, shadows, concrete and graffiti textures, and a cinematic camera that follows the line. Sounds synthesized in code.
```

Open `opus-5.5/index.html` in a browser to run it.
