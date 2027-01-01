# Finding the shots

Build it in this order. After step 5 you have a first version that runs. Step 6 is what makes it reliable.

- [Units](#units)
- [Step 1: Collect possible shuttles](#step-1-collect-possible-shuttles)
- [Step 2: Link them into runs](#step-2-link-them-into-runs)
- [Step 3: Pick the shuttle's path](#step-3-pick-the-shuttles-path)
- [Step 4: Score possible hits](#step-4-score-possible-hits)
- [Step 5: Choose the best series of hits](#step-5-choose-the-best-series-of-hits)
- [Step 6: Let real flights decide](#step-6-let-real-flights-decide)
- [Step 7: Finishing touches](#step-7-finishing-touches)
- [Test it](#test-it)

## Units

- **Picture positions** `(x, y)`: pixels divided by the picture's longer side, for both x and y. So 0.01 is 1% of the picture width. y points down.
- **Time**: about 30 frames a second. Use every second frame of a 60 fps video. Gaps are in frames, and limits on play are in milliseconds.
- **Court**: metres. x runs across the court (0 to 6.1), y along it (0 to 13.4, net at 6.7) and z up.

All numbers are starting values. Tune them on your own videos.

## Step 1: Collect possible shuttles

For each frame, keep a list of `(x, y, confidence)`.

**With a neural network.** Keep *every* bright spot of its heat map above about 0.15, not only the brightest. Wrong spots are removed later, but a missing shuttle cannot be brought back. If the shuttle is only a few pixels wide, cut the picture into overlapping tiles and run the network on each.

**With motion, as a second opinion.** Compare each frame with the ones 0.13 s before and after. Keep small things that are in this frame and in neither of the others:

```
change = min(|now - before|, |now - after|)          # for each pixel
limit  = max(7, 5 * the usual change of this pixel)  # of 255 levels, median over ~40 pairs of frames
keep small groups of pixels where change > limit and almost nothing around them moved
```

**Then remove what stands still.** A spot that is lit in more than 2% of all frames (and in more than 12) is a lamp or a shuttle on the floor.

## Step 2: Link them into runs

A run is a series of points that moves smoothly. Go through the frames in order and offer each point to the runs that are still open:

```
for each open run r and each point p of this frame:
    wait = frames since the last point of r
    if r has at least 2 points:
        v         = speed of r over its last 2 or 3 points      # per frame
        predicted = last point of r + v * wait
        radius    = 0.006 + 0.45 * |v| * wait
    else:
        predicted = last point of r
        radius    = 0.05 * wait
    off = distance(p, predicted)
    if off < radius:
        cost = off / radius - 0.3 * confidence(p) - 0.02 * min(length of r, 10)

give points to runs, lowest cost first. Each point and each run is used once
a point that no run took starts a new run
close a run after more than 4 frames without a point
```

Keep runs with at least 4 points that travel more than 0.012.

## Step 3: Pick the shuttle's path

Some runs are shoes, rackets or the next court. The shuttle's runs are long, clear and fast, and they start and end near a player.

**Reach.** You need this again in step 4. `reach(point, player)` is how far a point is from where the player can hit, in body heights. Make the player's box wider by 0.45 body heights on both sides and taller by 0.75. Inside it the reach is 0. Outside it is the distance to the box divided by the body height.

```
worth(run) = 0.5  * sum of confidences
           + 0.25 * number of points
           + 14   * min(travelled distance, 0.5)
           - 1.2  * reach(first point, nearest player)     # at most 2
           - 1.2  * reach(last point, nearest player)      # at most 2
           - 1.5
           - 3 if it stays within one player's reach and is slower than 1 m/s
```

For metres in the picture, take a player as 1.7 m tall.

Then find the best chain with dynamic programming, over runs in order of their start:

```
best[j] = worth(j) + max(0, max over earlier runs i of best[i] - jump(i, j))

jump(i, j):
    wait = first frame of j - last frame of i
    if wait < -1:   not allowed, they overlap
    if wait is 45 or more:   0         # the shuttle can be anywhere by now
    extra = distance(end of i, start of j) - (0.03 + 0.035 * max(wait, 1))
    return min(6, 40 * extra) if extra > 0 else 0
```

Follow the best chain back. Its points are the **path**.

> **Tip.** A run sometimes slides from the shuttle onto a white shoe. Also offer the pieces you get when you cut each run wherever another run starts or ends.

## Step 4: Score possible hits

Test every frame that has a path point within 12 frames, and every frame with a sound.

### The turn

Measure the speed just before (`v1`) and just after (`v2`) the frame:

- Fit a straight line through the nearest 4 points on that side, within 8 frames.
- With fewer than 2 points that close, fit a parabola through the nearest 6 to 10 points. They may span 14 frames and start up to 12 frames away. This carries the flight across the blur of a hard hit.
- Extend both fits to the tested frame. That gives the place of the hit, and `v1` and `v2`.

Gravity also bends a flight, so a lob at its top looks like a slow turn. Take out what gravity can explain:

```
metre = player's box height / 1.7                                      # a metre at this player, in the picture
fall  = 9.81 * metre * (seconds per frame)^2 * (frames between the middles of both fits)
dv    = v2 - v1
dv.y  = dv.y - clamp(dv.y, 0, fall)
turn  = |dv| / (|v1| + |v2| + 0.004)                                   # 0 = straight on, 1 = turned back
```

If only one side was seen, use `turn = 0.5`. If the two fits meet more than 0.08 apart, multiply the turn by 0.6.

### The sound

A racket hit is a short, bright sound. So are footsteps and other courts, so sound only *helps* a hit.

```
mono audio at 16 kHz, windows of 512 samples every 80 samples (5 ms)
level = log(1 + 100 * |spectrum|), only above 1500 Hz
rise  = mean over frequencies of max(0, level now - level 2 windows ago)
z     = (rise - median of the ~2 s around it) / robust spread          # 1.48 * median absolute deviation
keep peaks with z > 6 that are the highest within 100 ms
```

Sound and picture can be off by 0.1 s or more, and sound needs about 3 ms for each metre. Find the shift that best lines up loud sounds with clear hits, and correct for it first.

### The score

For each player at each tested frame:

```
loud  = z of the nearest sound * max(0, 1 - its distance in ms / 70)
trust = min(1, turn / 0.25)        # a sound during a smooth flight comes from somewhere else
                                   # use 1 if only one side was seen or the fits do not meet
score = 1.35 * turn
      + 0.65 * min(1.2, max(0, loud - 3) / 15) * trust
      - 3.5  * reach(place, player)
```

Keep scores above 0.3. For each player keep only the best candidate within 3 frames.

**When the shuttle left the picture.** If a sound has `z >= 12` and no path point lies within 4 frames, add a candidate for each player you can see, with no place and `score = 0.35 + 0.65 * min(1, z / 30)`.

## Step 5: Choose the best series of hits

This is the heart of it. Look for the series of hits with the highest total score, over the whole video at once.

The rules of the game do most of the work:

| Rule | Value |
|---|---|
| The players take turns | always |
| Shortest time between two hits | 260 ms |
| Longest time between two hits | 2600 ms |
| Shortest time from the end of a rally to the next serve | 2600 ms |
| Price of each hit | 1.05 |
| Price of each rally | 1.1 |
| Lowest score for the last hit of a rally | 0.95 |

The price of a hit keeps one flight from being cut into several. A hit has to earn it with its own score, or with the flights it makes possible.

```
# candidates in order of time. done(t) = best total of everything that ended before t, 0 at first

for each candidate j:
    # either j is the serve of a new rally ...
    best[j] = done(time[j] - 2600) - 1.1 + score[j] - 1.05 + serve(j)
    from[j] = none

    # ... or it answers hit i
    for each earlier i by the other player, 260 to 2600 ms before j:
        total = best[i] + score[j] - 1.05 + flight(i, j)
        if total > best[j]:
            best[j] = total;  from[j] = i

    # the rally may end here
    if from[j] is a hit and score[j] >= 0.95 and j has a turn or a sound:
        offer best[j] + last(j) as done(time[j])
```

Remember for each `best[j]` which `done` it was built on. Then follow everything back from the best `done`. That gives all rallies and their hits.

**First version, without a camera matrix.** Set `flight`, `serve` and `last` to 0. Hits then get no help from flights, so lower the price of a hit to 0.7 and the lowest score for a last hit to 0.6. With the normal prices and no sound it finds nothing. This version finds most hits but also invents many (see [Test it](#test-it)), so go on to step 6 if you can.

**`serve(j)`** uses the laws of badminton. At a serve both players stand still in diagonal service courts, and the shuttle is hit low:

| What you see | serve(j) |
|---|---|
| Both stand right and the shuttle is low | 0 |
| You cannot tell | -0.2 |
| They do not stand for a serve, or the shuttle is above about 2.1 m | -0.6 |

`flight` and `last` come next.

## Step 6: Let real flights decide

You need the camera matrix `P` (3 x 4) for this. It turns a court position in metres into a picture position. [Finding the court](COURT.md) shows how to get it.

### How a shuttle flies

Air slows a shuttle down a lot. With a top falling speed of about 6.8 m/s:

```
acceleration = (0, 0, -9.81) - k * |v| * v          k = 9.81 / 6.8^2 = 0.212
```

Calculate it in small steps (midpoint or Runge-Kutta). Use steps of 1/60 s or less right after the hit, where it brakes hardest.

### Fit a flight between two hits

Find the start place and start speed (6 numbers) whose flight best matches the path points between hits `i` and `j`. Use least squares such as Levenberg-Marquardt. Make all of these small:

| Term | Divided by |
|---|---|
| Distance of each point from the flight in the picture (`e`) | 0.0025, then `e / sqrt(1 + (e/8)^2)` so that wild points count less |
| Start, across and along the court, from the hitter's feet | 0.8 m |
| Start height from 1.7 m | 0.8 m |
| End, across and along the court, from the receiver's feet | 0.8 m |
| End height from 1.4 m | 1.1 m |
| Start speed above 50 m/s | 10 m/s |
| End more than 1.2 m outside the court | 0.2 m |

The feet are the middle of the bottom of the player's box, put on the floor with `P`. Try a few first guesses, from flat and fast to high and slow, and keep the best result. You need at least 4 points.

Every row except the first says how far the flight had to be *forced* to fit the players. The sum of their squares is the **strain**.

### Turn it into a score

```
hit_by = points within 0.01 of the flight
missed = the other points between the two hits
forced = 0.08 * strain + 0.012 * max(0, start speed in km/h - 250)

flight(i, j) = max(-1, 0.07 * hit_by - 0.12 * missed - 0.7 * forced)
flight(i, j) = -1 if no flight could be fitted
```

The start speed is also the speed of the shot. [Measuring the speed](SPEED.md) shows how to make it more exact, and what to do with smashes.

Put the score into step 5. It changes the result in three ways:

- A **false hit** in the middle of a flight gains nothing, because one flight already explained all those points.
- A **missed hit** costs a lot, because one flight cannot explain a path that turns back.
- Points on **another court** do not fit a flight between these two players.

Fitting is the slow part. Store each result, and skip a pair when even a perfect flight (`0.07 * frames between them`) could not beat the best total so far.

**`last(j)`** works the same way for the points after the last hit, without a known end. Count it half, because it proves less.

### When the path is wrong

If the flight between two hits is poor, the path may have followed the wrong thing. Before giving up:

1. Try the runs from step 2 that were left out of the path.
2. Calculate about 120 flights that could join the two players in that time, with slightly different start and end places. Take the one that passes within 0.02 of the most points from *step 1*, and fit again with those points. Ask for at least 5.

The second one finds shuttles that were seen too rarely to form a run.

## Step 7: Finishing touches

**Move each hit to the right frame.** Sound and turn can be a few frames off. Take the path points within 10 frames of the hit:

```
for each way to split them in two, with at least 4 points on each side:
    error = error of a parabola through the first part + the same for the second part
move the hit to the split with the lowest error, if
    - it is at most 6 frames away (2 if the hit was heard), and
    - its error is less than half of both the error at the old frame and the error of one single parabola
```

Leave the hit alone when a single parabola already fits to within 0.002 on average, and never bring two hits closer than 260 ms. Do not move the serve, because nothing flew before it.

**Read it more than once.** Run steps 2 to 6 on the points of the neural network, on those of the motion search, and on both together. Give each rally its proof: the sum of `score - 1.05` and `flight` over its hits. Keep the rallies with the most proof that do not overlap.

**Close small gaps.** If one rally ends and another starts within 2600 ms, the other player hits first and nobody stands ready for a serve, it was one rally.

## Test it

Test with made-up rallies before you use real video. You know every answer, so mistakes are easy to find.

1. Choose a camera matrix, two players and a list of hits.
2. Calculate the flights between the hits with the formula in step 6, and project them into the picture.
3. Add noise of about 0.001, remove 15% of the points, and remove the points within 2 frames of each hit.
4. Add false points: a shoe that moves with a player, and random spots.
5. Run everything and compare. Count a hit as found when the player is right and the time is within 200 ms. Count what was missed *and* what was invented.

For comparison, this is what a plain version of steps 2 to 7 gave on such made-up videos. It was written from this guide alone, without `serve`, the second tries for a wrong path, and the last two parts of step 7:

| Version | Videos | Hits found | Invented |
|---|---|---|---|
| With flights and sound | 6 | 180 of 183 | 13 |
| With flights, no sound | 6 | 178 of 183 | 16 |
| No flights, with sound | 10 | 295 of 307 | 97 |
| No flights, no sound | 10 | 281 of 307 | 91 |

Made-up shuttles fly exactly by the formula of step 6, and real video is harder. So these numbers show that the steps work together, not how good the method is on your clips.

Then mark the hits of a few real clips by hand, and keep some of those clips apart. Never tune on them. Numbers from clips you tuned on look better than they are.
