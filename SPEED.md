# Measuring the speed

How fast did the shuttle leave the racket? This guide answers that from one camera, and also says how far off the answer may be.

You need the hits from [Finding the shots](ALGORITHM.md) and the camera matrix `P` from [Finding the court](COURT.md).

- [What speed means](#what-speed-means)
- [Way 1: Distance and time](#way-1-distance-and-time)
- [Way 2: Fit the flight](#way-2-fit-the-flight)
- [Way 3: Try thousands of smashes](#way-3-try-thousands-of-smashes)
- [Get the moment of the hit right](#get-the-moment-of-the-hit-right)
- [When nothing can be measured](#when-nothing-can-be-measured)
- [Test it](#test-it)

| Way | Good for | Needs |
|---|---|---|
| 1. Distance and time | A quick estimate for fast, flat shots | Both hits |
| 2. Fit the flight | Every shot except smashes | At least 5 sightings |
| 3. Try thousands of smashes | Smashes, which are seen on a few frames only | The hit, and the reply or at least 3 sightings |

## What speed means

A shuttle brakes harder than any ball. A smash loses **half its speed about every 3 metres**. One that leaves the racket at 300 km/h arrives at well under 100.

So always say *where* a speed was measured. This guide measures it **at the racket**, which is also what people mean by "a 300 km/h smash". An average over the court is a much lower number, and the two cannot be compared.

The braking follows one number `k`:

```
acceleration = (0, 0, -9.81) - k * |v| * v
k = ln(2) / H                                # H: metres in which the speed halves
```

`H` depends on the shuttle. High-speed films of smashes give about 2.9 to 3.3 m for single shots and 3.35 m as a general figure ([Collet, 2026](https://arxiv.org/abs/2601.01412)). Use 3.1 m for smashes. The shot guide uses `k = 0.212`, which is 3.3 m, and that is close enough for everything else.

## Way 1: Distance and time

For a fast, flat shot, gravity matters little and the speed has a simple formula. With the distance `d` in metres between the places where both players hit it, and the time `T` in seconds between the hits:

```
speed at the racket = (exp(k * d) - 1) / (k * T)          # metres a second. Times 3.6 for km/h
```

Use the places where the shuttle was *hit*, not only the feet. A smash is hit about 2.5 m above the floor and met at about 1 m.

Do not use it for clears, lifts and drops. They fly in a high curve, so their way is much longer than `d`.

## Way 2: Fit the flight

The shot guide already fits a flight between two hits, in step 6. Its start speed is the speed at the racket.

**Do not use it for smashes.** It is made for all kinds of shots, so it expects the shuttle to be hit at about 1.7 m and not too fast. In the [test](#test-it) it read smashes 15 to 20% too low. Use way 3 for them.

Three changes make it a better measurement:

**Let early sightings count more.** They say most about the start. Multiply the error of each sighting by

```
max(0.1, exp(-seconds after the hit / 0.4))
```

Do not use *only* the first few frames. One camera cannot see depth over such a short way, so the result gets much worse.

**Calculate how far off it may be.** Two things add up:

- *The sightings.* Least squares gives this: take the covariance of the 6 numbers, `inverse(J^T J) * max(1, remaining error per sighting)`, in the direction of the start speed.
- *The camera.* Move the points that fixed the camera by about 0.2% of the picture width at random, 6 times. Find the camera and fit the flight again each time. See how much the speed changes.

Combine both with `sqrt(a^2 + b^2)`. Never show less than 12% of the speed. A perfect-looking fit can still be that far off.

**Hide what is not good enough.** Show no speed when

- fewer than 5 sightings, or fewer than 60% of them, lie within 1% of the picture width of the flight, or
- the speed may be off by more than 45%.

## Way 3: Try thousands of smashes

A smash crosses the court in less than half a second. The camera often catches it on a few blurred frames only, so a fit has too little to hold on to. But a lot is known anyway: where the hitter stood, how high a smash is hit, how a shuttle brakes, and where and when the other player met it.

So turn the question around. Make up thousands of smashes that *could* have happened, and see which ones agree with the video.

### Make up smashes

Draw these at random. The spread is one standard deviation:

| What | Middle | Spread |
|---|---|---|
| Hitter's place on the floor, across and along | measured, a little in front of the feet | 0.35 m |
| Height of the hit | 2.45 m | 0.2 m |
| Place of the reply, across and along | measured, a little in front of the feet | 0.5 m |
| Height of the reply, from 0.05 to 2.6 m | 0.95 m | 0.45 m |
| `H`, the half-speed distance | 3.1 m | 5% |
| Moment of the hit | measured | 0.025 s, or 0.015 s if it was heard |
| Time between both hits | measured | 0.035 s, or 0.02 s if both were heard |

For each one, find the start speed that brings the shuttle from the hit to the reply in that time. Newton's method needs about 5 rounds: try a start speed, see where the shuttle ends up, correct. Way 1 gives a good first guess.

**If nobody hit it back,** there is no end. Draw the start speed (200 km/h, times or divided by 1.65), the angle (10 degrees down, spread 5) and the direction (towards the other half) instead.

### Give each one a weight

Look at *every* recorded frame between the two hits, also of a 60 fps video, and at everything that could be the shuttle in it. Leave out spots on a player's body and spots that stay in one place.

```
log weight = 0

for each frame with at least one spot:
    d     = distances from the calculated place to each spot        # in picture widths
    peak  = 0.35 / (2 * pi * 0.008^2) / (1 + usual number of spots in a frame)
    log weight += 0.6 * log(0.65 + peak * sum of exp(-d^2 / (2 * 0.008^2)))

# only if somebody hit it back:
log weight -= 0.5 * (log(speed / 200 km/h) / 0.5)^2                 # very slow and very fast smashes are rarer
log weight -= 0.5 * ((distance of the reply from the shoulder - 0.95) / 0.2)^2
                                                                    # an arm with a racket. Shoulder: 1.2 m above the feet
```

- **0.65** is the chance that the shuttle was not seen in a frame. So a missing sighting costs little, and false spots cannot decide alone.
- **0.6** is there because sightings after each other share their errors.
- After a smash reached the floor or hit the net (below 1.5 m at y = 6.7), the frames say nothing more about it.

### Read the answer

Sort all smashes by speed and use their weights. The **speed is the weighted median**. The range from 16% to 84% holds two thirds of the weight, and half of its width is how far off the speed may be.

Most random smashes get hardly any weight, so draw in rounds of 1500:

1. Draw the first round as in the table.
2. Calculate the weighted mean and the weighted spread of the drawn numbers.
3. Draw the next round around that mean, with 1.3 times that spread (as a variance), and correct each weight for how likely it was to be drawn.
4. Stop after at least 4 rounds, when `1 / sum of weight^2` is above 150 (with weights that add up to 1). Stop after 12 in any case.

This is called adaptive importance sampling.

**Be strict.** Never show less than 10% as the possible error, or 15% without a reply. Without a reply, show a speed only when at least 3 sightings lie on the flight, the sightings are at least 50 times likelier with a flight than by chance, and the speed is known to 30%.

**Use the other smashes.** If the same player has at least two other measured smashes in the video, measure again. Use their average in place of 200 km/h, and 0.3 in place of 0.5 for its spread.

## Get the moment of the hit right

At 30 frames a second a fast smash covers 2 to 3 metres in one frame, so a hit that is noted one frame late makes a big error.

- **Use the sound.** It tells the moment far better than the picture. Take off its way to the microphone: 3 ms for each metre. In a broadcast the microphone stands beside the court, not at the camera, so measure that delay from many hits first.
- **Watch for jumps.** Feet in the air, put on the floor with `P`, land too far from the camera, often by a metre. Use the place between take-off and landing instead, and add about 0.7 of the height of the jump to the height of the hit.
- **Distrust a quick reply.** If the reply seems to come within 250 ms, the hit was probably noted too late. Try moments up to 120 ms earlier and weigh them by how well the sightings agree.

## When nothing can be measured

Sometimes you want a number for every shot. Then take the middle speed of measured shots of the same kind in the same video, and count those with a similar distance and time more. Keep the order that badminton has: in one rally a smash is faster than a drop or a net shot.

**Always mark such a number as a guess.** It is not a measurement.

## Test it

Nobody knows the real speed of a smash in an ordinary video, so start with made-up shots. Choose a speed, calculate the flight, project it into the picture and add errors. Then measure it and compare.

For comparison, this is what the three ways gave, written from this guide alone:

| Shots | Way | Speed shown | Typical error | 9 of 10 within |
|---|---|---|---|---|
| Smashes that were hit back, 130 to 400 km/h | 1 | all | 9 to 12% | 23 to 25% |
| The same | 2 | 55 to 95% | 15 to 20%, too low | 35 to 37% |
| The same | 3 | all | 8 to 9% | 20 to 25% |
| Smashes that nobody hit back | 3 | 167 of 300 | 11 to 14% | 27 to 28% |
| Slower shots | 2 | 400 of 400 | 6% | 14% |
| No shuttle to be seen, nobody hits it back | 3 | 0 of 150, as it should be | | |

- The first three rows are 482 smashes at 30 and 60 frames a second, with the moment of the hit from the picture or from the sound. The shuttle was seen on half of the frames, among false spots. Slower shots were seen on 85% of them.
- Way 1 is nearly as good as way 3 when a smash is hit back. What way 3 adds is an honest error: the real speed was inside the shown range for 66 to 69% of the smashes, and inside twice the range for 92 to 93%. It also works without a reply.
- The camera matrix was exact and the shuttles flew by the formula above. Real video has more errors, so expect worse. None of this was compared with a radar gun.

If you can film with two cameras, in slow motion or next to a radar gun, please share what you find.

## Earlier work

| Work | What it already does |
|---|---|
| Collet, [Shuttlecock velocity decay after smash and slice shots in badminton](https://arxiv.org/abs/2601.01412) (2026) | Measures with high-speed cameras how fast a shuttle slows down. The half-speed distance here comes from it |
| Huang et al., [Monocular Badminton Speed Estimation with Air Drag and Court Geometry](https://arxiv.org/abs/2611.00031) (2026) | Fits a flight with drag to the video of one phone, with the court lines as the scale, and compares it with two cameras. The typical difference was 13.3%, and 8.6% with a fit that starts at the net |
| [MonoTrack](https://arxiv.org/abs/2204.01899) (Liu and Wang, 2022) | Fits a 3D flight with drag between two players |

Adaptive importance sampling is a standard method in statistics. Way 3 uses it to join the sightings, the players' places, the reply and the sound, where the works above look for one best flight. This is not a claim that nobody did it before.
