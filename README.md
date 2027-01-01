# Shuttle Strokes

How to find every badminton shot in an ordinary video: **when** the shuttle was hit, and **who** hit it. It also finds the court, so you know **where**, and measures **how fast** the shuttle was.

These are algorithms, not a program. They are written in plain steps with pseudocode, so you can build them in any language and with any shuttle tracker.

| Guide | What it does |
|---|---|
| **[Finding the shots](ALGORITHM.md)** | From shuttle positions to hits, players and rallies |
| **[Finding the court](COURT.md)** | From a picture to the camera position |
| **[Measuring the speed](SPEED.md)** | From a hit to the speed at the racket, and how far off it may be |

The first two also work alone. Together they work best: the court guide gives the camera matrix that the other two need for their flights.

## How the shots are found

The simple way to find a hit looks at one moment at a time: did the shuttle change direction here? That breaks easily. The shuttle is blurred right when it is hit, trackers lose it, and shoes, rackets and other courts look like it.

This method asks a bigger question: **which series of hits explains the whole video best?**

1. **Collect** everything that could be the shuttle, not only the best guess in each frame.
2. **Link** those points into smooth runs, and pick the chain of runs that travels between the players.
3. **Score** every moment that could be a hit. Did the shuttle turn more than gravity can explain? Could a player reach it? Was there a sound?
4. **Fly** a shuttle, with gravity and air drag, from each possible hit to the next. Does a real flight match what the camera saw?
5. **Choose** the series of hits with the best total score. Players take turns, a rally starts with a serve, and the shuttle has to get from one hit to the next.
6. **Adjust** each hit to the exact frame where one flight ends and the next begins.

A weak hit can survive because the flights around it only make sense with it. A strong false one can be dropped because no flight leads to it.

## What you need

| Input | Needed? | Where to get it |
|---|---|---|
| Possible shuttle positions in each frame | Yes | A tracker such as [TrackNetV3](https://github.com/qaz812345/TrackNetV3), or simple motion detection (step 1) |
| A box around each player | Yes | Any person detector |
| Camera position (a 3 x 4 projection matrix) | Recommended | [Finding the court](COURT.md), or marks set by hand. Without it you have to leave out the flights, and many more false hits come through |
| Sound | Optional | The video's own audio track |

Check the licence of every model you use. This repository contains none.

## What you get

- The time of each hit, the player who made it and where the shuttle was
- The hits grouped into rallies
- With a camera matrix: the 3D flight of each shot, and [its speed](SPEED.md) at the racket

Not covered: naming shots (smash, drop, clear). The speed guide needs to know which shots are smashes.

## Limits

- Made for **singles with a camera that stands still**. In doubles, use the two sides instead of the two players for taking turns. Who of a pair hit it is harder.
- The numbers in the guide are **starting values**. They were set by hand on a small number of phone and broadcast clips. The steps were also checked on [made-up videos](ALGORITHM.md#test-it), [made-up courts](COURT.md#test-it) and [made-up smashes](SPEED.md#test-it). There is no independent benchmark on real ones yet, so test on your own.
- One camera sees depth poorly. Speeds are estimates, so always show how far off they may be.
- Fast exchanges at the net, where the tracker sees almost nothing, are the hardest part.

## Earlier work

Many parts of this are known ideas, and these papers deserve the credit for them. Those for the court and the speed are in their own guides.

| Work | What it already does |
|---|---|
| [MonoTrack](https://arxiv.org/abs/2204.01899) (Liu and Wang, 2022) | The closest relative. Hits alternate between players, two hits keep a minimum distance in time, each hit has a cost, and dynamic programming picks the best series. It also fits a 3D flight with drag that starts and ends near the players and stays near the court |
| [TrackNetV3](https://github.com/qaz812345/TrackNetV3) | Finds the shuttle in video with a neural network and an estimated background |
| [Yan, Christmas and Kittler](https://bmva-archive.org.uk/bmvc/2007/papers/paper-39.pdf) (2007) | Joins ball sightings into short tracks and finds the best path through them, for tennis |
| [TT3D](https://arxiv.org/abs/2504.10035) (2025) | Cuts a table tennis rally into smooth curves with dynamic programming, with a cost for each new curve |
| [Birdseye](https://arxiv.org/abs/2612.20641) (2026) | Full 3D badminton rallies. Its baselines keep a hit only when no single flight explains both sides of it |
| [Decorte et al.](https://openaccess.thecvf.com/content/CVPR2024W/CVsports/papers/Decorte_Multi-Modal_Hit_Detection_and_Positional_Analysis_in_Padel_Competitions_CVPRW_2024_paper.pdf) (2024) | Finds padel hits from sound and video together |

What the shot guide does differently from MonoTrack:

- **Flights help choose the hits.** MonoTrack first picks the hits and then fits the flights. Here the quality of each flight is part of the score that picks them.
- **No trained hit detector.** One readable score joins the turn of the shuttle (with gravity taken out), the reach of the player and the sound.
- **Serves and rallies are part of the same search.** Where a rally starts and ends is not decided beforehand.

This is not a claim that nobody did it before. If you know earlier work that belongs here, please open an issue.

## Contributing

Corrections, better starting values, test results and links to your own version are welcome. Open an issue or a pull request.

## Licence

[MIT](LICENSE). Use it for anything, also commercially. Keep the copyright notice when you copy the text.
