# Souls Boss

The gold prompt for this test. Fire it once at any model and compare the result with the Opus 5.5 build in `opus-5.5/`.

```
Build a dark-fantasy boss fight in the browser, one runnable HTML file. Third-person 3D: you walk into a ruined arena and face one giant boss alone. Every swing, roll, block and heal costs stamina, so winning means reading the boss, learning its attacks and punishing the openings. Halfway through, it changes into something faster and nastier. You will die a lot, and the moment you finally win should feel earned.

It should feel heavy, dangerous and beautiful, like a scene from a big-budget game, not a tech demo: a boss with presence, an arena with mood and light, hits you feel through the screen and a fight that is hard but always fair. You decide the details: the boss, its moves, the arena, the weapons and what extra makes the fight unforgettable. Then play it like a first-time player, fix whatever is cheap, ugly, unfair or confusing, and keep improving until you would proudly put it in a YouTube video.
```

## How the Opus 5.5 build was made

`opus-5.5/index.html` is the build by `claude-opus-5-5` on high effort. It was one-shot from the first prompt below, with no feedback. The gold prompt above folds what we learned into one shot, so this build is the bar to match or beat.

```
Build a dark-fantasy boss fight in the browser. One runnable HTML file. Third-person 3D: you face one giant boss in a ruined cathedral arena. You have light and heavy attacks, a dodge roll with invincibility frames, a block, and a stamina bar that every action drains. Lock-on camera. The boss has readable wind-ups, combos and a second phase at half health where it gets faster and changes its moves. Healing flasks with a limited count. Hit stop, camera shake, a big health bar with the boss's name, and a 'YOU DIED' or 'VICTORY' screen. Moody lighting, fog, and sounds synthesized in code.
```

Open `opus-5.5/index.html` in a browser to run it.
