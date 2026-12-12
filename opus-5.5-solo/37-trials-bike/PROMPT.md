# Trials Bike

The gold prompt for this test. Fire it once at any model and compare the result with the Opus 5.5 build in `opus-5.5/`.

```
Build a motorbike stunt game in the browser, one runnable HTML file. A 3D world seen from the side: you ride left to right over a brutal obstacle course of ramps, rocks, logs, stacked crates, steep climbs and big gaps, and the only way through is real physics. Throttle, brake and shifting your weight forward and back decide whether you land the jump, wheelie up the wall or go over the handlebars and tumble like a ragdoll. It starts easy and becomes punishing, with checkpoints, a timer and faults, so you always want one more try.

It should feel weighty, tense and satisfying, like a polished game you would pay for, not a physics demo. A world worth looking at, a camera that frames every jump, an engine you can hear working and crashes that hurt to watch. You decide the details: the tracks, the look, the scoring, what extra makes it addictive. Then play it like a first-time player, fix whatever is boring, ugly, unfair or confusing, and keep improving until you would proudly put it in a YouTube video.
```

## How the Opus 5.5 build was made

`opus-5.5/index.html` is the build by `claude-opus-5-5` on high effort. It was one-shot from the first prompt below, with no feedback. The gold prompt above folds what we learned into one shot, so this build is the bar to match or beat.

```
Build a physics motorbike stunt game in the browser. One runnable HTML file. 3D graphics on a 2D side-scrolling track: you ride left to right over ramps, rocks, logs, stacked crates, steep climbs and big gaps. Real bike physics: throttle, brake, and lean forward or back to balance in the air and on hills. Crash if the rider's head hits the ground, with a ragdoll fall. Three tracks from easy to brutal, checkpoints, a fault counter and a timer, a medal for each track. Dust, engine sound and crash sounds synthesized in code. Make it feel weighty and fun.
```

Open `opus-5.5/index.html` in a browser to run it.
