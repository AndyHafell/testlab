# Ghost Car AI — F1 racing AI lab

The gold prompt for this test. Fire it once at any model and compare the result with the Opus 5.5 build in `opus-5.5/`.

```
Build a racing AI lab in the browser, one runnable HTML file. A hundred F1 cars learn to drive a 3D stunt track entirely by themselves, each steered by its own small neural network, evolving generation after generation while you watch. They start out hopeless and slowly become fast, and every F1 car is on screen at once as a ghost overlaid on the same track, so the whole species learning is the show. The track has drama from the first second: drops, jumps and places to fall off, so there is always something happening.

It should feel like a live F1 broadcast, not a science demo. Beautiful F1 cars and a world worth looking at, cameras that find the action on their own, and a dashboard that makes it obvious what is happening and how much the cars have improved. You decide the details: the track, the look, the cameras, what to show and what extra makes it fun. Then watch it like a first-time viewer, fix whatever is boring, ugly or confusing, and keep improving until you would proudly put it in a YouTube video.
```

## How the Opus 5.5 build was made

`opus-5.5/index.html` is the build by `claude-opus-5-5` on high effort. To be upfront, it was not one-shot from the prompt above. It started from this first prompt:

```
Build a racing AI lab in the browser. One runnable HTML file. A 3D stunt race track with curves, a ramp and a loop. 100 cars drive it at once, each steered by its own small neural network that reads distance sensors. Generation one drives badly. After each round the furthest cars breed the next generation with mutation, so you watch them learn the track lap by lap. Every car is a see-through ghost overlaid on the same track, the leader highlighted. A clean dashboard: generation, best distance, a best-per-generation chart, speed up the simulation, chase / top-down / orbit cameras, show sensors, and save or load the best brain.
```

It then got two rounds of feedback: make the track exciting from the start (drops, jumps, falls), much better graphics and an F1-style car, better cameras around the car, and a clearer explanation of generations; then let cars bounce off walls instead of dying instantly, and keep the helicopter camera from being blocked by buildings. The gold prompt above folds what we learned into one shot, so this build is the bar to match or beat.

Open `opus-5.5/index.html` in a browser to run it.
