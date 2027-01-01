# Finding the court

This gives you the camera matrix `P` that [the shot algorithm](ALGORITHM.md) uses to fly a shuttle from hit to hit. It also tells you where the players stand in metres.

The idea: guess many cameras, draw the court as each of them would see it, and keep the one whose lines fall on the painted lines.

- [Units and the court](#units-and-the-court)
- [Step 1: Make a picture without players](#step-1-make-a-picture-without-players)
- [Step 2: Find thin bright lines](#step-2-find-thin-bright-lines)
- [Step 3: Guess cameras from four lines](#step-3-guess-cameras-from-four-lines)
- [Step 4: Score each camera](#step-4-score-each-camera)
- [Step 5: Move the lines onto the paint](#step-5-move-the-lines-onto-the-paint)
- [Step 6: Accept it or ask](#step-6-accept-it-or-ask)
- [When the lines are not enough](#when-the-lines-are-not-enough)
- [Test it](#test-it)

It works for one camera position at a time. Start again after every cut, and whenever the camera moves or zooms.

## Units and the court

Shrink the picture until its longer side is 960 pixels. All pixel numbers below are for that size.

The court is in metres: x runs across (0 to 6.1), y along (0 is the end nearest the camera, 13.4 the far end) and z up.

| Lines | Where |
|---|---|
| Along the court, full length | x = 0, 0.46, 5.64, 6.1 |
| Centre line, in two parts | x = 3.05, from y = 0 to 4.72 and from 8.68 to 13.4 |
| Across the court | y = 0, 0.76, 4.72, 8.68, 12.64, 13.4 |
| Top of the net (not on the floor) | y = 6.7, z = 1.55 |

A camera is 7 numbers: the focal length `f` (divided by 960), the place `x, y, z`, and the heading, pitch and roll. Take the middle of the picture as the middle of the lens. `P = K [R | t]` follows from them.

**For the shot algorithm,** divide the first two rows of `P` by 960. Picture positions are then pixels divided by the longer side, as it expects.

## Step 1: Make a picture without players

Take about 25 frames spread over the time the camera stood still. For each pixel, use the middle value (median) in grey. Players move, so they disappear, and the court stays.

## Step 2: Find thin bright lines

A court line is brighter than the floor on *both* sides. A white wall is not, so compare each pixel with both of its sides:

```
smooth = mean of each 2 x 2 block
for reach in 4, 7 pixels:
    for each direction: horizontal, vertical, both diagonals
        thin = max(thin, min(smooth - smooth on one side, smooth - smooth on the other side))
paint = clamp(thin / 25, 0, 1)                 # grey levels from 0 to 255
set paint to 0 within 8 pixels of the edge
```

Also make a softer map, so that a near miss still counts a little. `soft` is the highest of: `paint` here, 0.85 x `paint` 1 pixel away, 0.6 x 2 pixels away and 0.3 x 4 pixels away.

## Step 3: Guess cameras from four lines

**Find the lines.** Take the pixels with `paint > 0.45` and find straight pieces with a Hough transform (OpenCV's `HoughLinesP` with 1 pixel, 0.5 degrees, 40 votes, pieces of at least 45 pixels and holes up to 6). Join pieces within 5 pixels of the same straight line, longest first, and measure how much of the line they cover.

**Sort them into two groups.** A line can be in both:

- *Across* the court: it rises less than 0.45 pixels for each pixel sideways. Keep the 14 longest.
- *Along* the court: it rises more than 0.2 pixels for each pixel sideways. Keep the 10 longest.

Order the first group from near (low in the picture) to far, and the second from left to right.

**Try every match.** Two lines across and two along meet in four points. Two court lines across (`y`) and two along (`x`) also meet in four points. Each combination gives a homography `H` from the floor to the picture:

```
for each pair of picture lines across, each pair along:
    for each pair of court lines y1 < y2, each pair x1 < x2:
        H = homography from the 4 court points to the 4 picture points
        camera = real_camera(H)
        keep it if it exists
```

That is often several hundred thousand guesses. Calculate them in batches.

**Keep only real cameras.** Most matches are nonsense, and a simple check removes them without looking at the picture. Use picture positions measured from the middle of the picture and divided by 960. Call the columns of `H` `a`, `b` and `c`. In a real camera, both directions of the floor are at right angles and have the same scale. That gives two equations for the focal length:

```
p1 = a3 * b3            q1 = -(a1*b1 + a2*b2)
p2 = a3^2 - b3^2        q2 = (b1^2 + b2^2) - (a1^2 + a2^2)
f^2 = (p1*q1 + p2*q2) / (p1^2 + p2^2)          # no real camera if this is not above 0

divide the first two rows of a, b and c by f
size = (|a| + |b|) / 2
wrong = | |a| - |b| | / size + |a . b| / size^2
throw it away if wrong > 0.35
```

Then divide `a`, `b` and `c` by `size`, with the sign that puts the court in front of the camera. Make `a` and `b` exactly perpendicular and of length 1. The rotation is `R = [a, b, a x b]`, and the camera stands at `-R^T c`.

Also throw away cameras that nobody would use:

| | From | To |
|---|---|---|
| Focal length | 0.35 | 5 |
| x, y, z in metres | -14, -45, 0.5 | 20, -0.3, 20 |
| Heading, pitch, roll in radians | -1.2, -1.1, -0.12 | 1.2, 0.2, 0.12 |

## Step 4: Score each camera

Draw the 12 painted lines and the top of the net with 24 points each. Ignore points outside the picture. Each point counts for the length of line it stands for, at most 25 pixels. So long near lines count more than far ones that run together.

```
on     = mean of soft under all points, weighted by that length
weak   = the 25th percentile of the same mean for each line       # lines longer than 60 pixels
seen   = share of all points that are in the picture
length = total length of the drawn lines in pixels

score = 0.6 * on + 0.4 * weak
      - 0.6 * max(0, 0.55 - seen)
      - 0.4 * max(0, 1 - length / 2500)
```

`weak` matters: a wrong court often has a few lines on paint and the others on nothing.

**Use the players too, if you have boxes around them.** Put their feet on the floor with the camera and subtract:

- 0.8 x how wrong their height is, as a share, for people of 1.7 m (the median)
- 0.25 x how many metres they stand outside their own half (the mean, at most 5)

This stops advertising boards and the next court from winning.

Keep the 40 best cameras that differ clearly from each other.

## Step 5: Move the lines onto the paint

Four lines give a rough camera. Now use all of them. Draw every line with 60 points, and repeat with `reach` = 30, 20, 12, 8, 5, 4, 3, 3 pixels:

```
for each line:
    look up to reach pixels to both sides of each point
    find the one shift that puts the whole line on the most paint, near shifts first
    for each point: shift = the middle of the paint close to that common shift
change the 7 camera numbers so that the points move by their shifts         # weighted least squares
```

First agreeing on *one* shift for each line matters. Otherwise single points jump to a neighbouring line, such as from the singles to the doubles sideline.

Least squares needs a little damping, because one camera can hardly tell a longer lens from standing further back. Measure the 7 numbers in steps of (0.05, 0.5, 0.6, 0.3, 0.06, 0.03, 0.02) and pull each change towards 0 with 2% of the total weight.

**Measure the result.** `fit` says how much paint lies exactly under the lines:

```
near = max(paint, 0.6 * paint 1 pixel away)
fit  = mean over the lines in the picture of min(0.6, mean of near under the line)     # divide by at least 4 lines
total = fit + score
```

**Shake and repeat.** Take the camera with the best total. Change its 7 numbers a little at random, 400 times, with about (0.12, 0.8, 1.2, 0.4, 0.12, 0.05, 0.01) as the usual size. Move each one onto the paint again and keep the best total. This gets out of places where one line sits on the wrong paint.

## Step 6: Accept it or ask

A wrong court is worse than none, because every distance and speed that follows is wrong too. So do not use a weak result:

| Best total | Do this |
|---|---|
| Above 1.05 | Show the court and let the user say yes |
| 0.7 to 1.05 | Try again with other random numbers, a few times |
| Below 0.7 | Ask the user to mark the court |

The highest possible total is 1.6. Check these limits on your own videos.

**The limit alone is not proof.** In the [test below](#test-it), pictures with random white lines and no court sometimes passed it, and real courts with faint lines scored only a little higher. So use the players in the score, and let a person look at the result.

## When the lines are not enough

**Search without four lines.** When too few lines are found, try 90,000 random cameras of the kinds people use (behind a baseline, 0.5 to 4.5 m high, looking at the net). Keep the 100 with the best score, change them a little, keep the 100 best again, and make the changes 10% smaller each time. After 60 rounds go on with step 5. This needs the players' boxes to work well.

**Let the user mark points.** Ask for at least six: crossings of lines, the feet of the net posts and the tops of the net. Find the 7 camera numbers that put the court's points on the marks with least squares, from several starting places behind the court. Check the marks by leaving each one out and predicting it from the others. If one is off by more than 0.5 m, ask the user to move it.

**Let the game help.** In a hall without visible lines, the net alone does not fix the floor. What must be true in every match can: a player is equally tall at both ends, and at a serve both stand diagonally, behind their short service lines. Add these to the least squares.

## Test it

Draw made-up courts first. You know the right camera, so you can measure the error.

1. Choose a camera and draw the floor, the lines (4 cm wide) and the net as it sees them.
2. Add what confuses the search: the next court, letters on the wall and noise.
3. Find the court and compare its corners with the real ones, in pixels and in metres on the floor.
4. Do the same with pictures that have no court. Nothing should be accepted.

For comparison, this is what steps 2 to 6 gave. They were written from this guide alone, without players in the score:

| Made-up pictures | Court found | Largest error on the floor |
|---|---|---|
| Clear lines, seen from behind, from a corner and by a far television camera | 23 of 23 | 0.29 m |
| Faint lines with 30% missing, camera so close that the near end can be cut off | 21 of 21 | 0.41 m |
| No court, only letters and random white lines | wrongly accepted: 3 of 22 | |

It took 5 to 10 seconds for each picture on one processor core. Real halls are harder than drawings: lamps shine on the floor, other sports have lines there too, and lenses bend straight lines. Step 1, the players' part of the score and the three ways in the last section were not part of this test.

## Earlier work

| Work | What it already does |
|---|---|
| Farin, Krabbe, de With and Effelsberg, [Robust camera calibration for sport videos using court models](https://doi.org/10.1117/12.526813) (2003) | Finds the pixels of white lines, turns them into lines with a Hough transform and matches them to a model of the court. Steps 2 and 3 follow this idea |
| [MonoTrack](https://arxiv.org/abs/2204.01899) (Liu and Wang, 2022) | Uses it for badminton, with two lines across and two along, and splits the lines into the two groups in a better way for cameras at the side |

What this guide adds to them: matches that no real camera could see are removed before the picture is looked at, the net and the players are part of the score, and the whole camera is moved onto the paint at the end. Each of these may exist elsewhere too.
