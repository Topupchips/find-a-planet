# Hunt for new planets with NASA's data

From my reel: I made an AI find the tiny dips in starlight that planets cause, then let it loose on hundreds of stars. Here's the whole thing. Free, runs in your browser.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Topupchips/find-a-planet/blob/main/find_a_planet.ipynb)

## How it works

1. **Install a free Python library called lightkurve.** It talks to NASA's archive for you.
2. **Download real telescope data.** NASA's TESS telescope measures each star's brightness every 2 minutes. All of it is public.
3. **Clean it up and look for repeating dips.** A planet passing in front of its star makes it dim by around 0.01% to 1%, on a steady rhythm. The dip-finder (BLS) tries thousands of rhythms and scores each one.
4. **Let it loose on hundreds of stars.** It grabs the real list of stars TESS watched in a sector and flags the strongest repeating dips.
5. **Check what's known.** It compares your finds against NASA's public list of TESS planet candidates (TOIs). Anything not on the list is worth a closer look.

## Honest notes

- Most "new" dips are two stars eclipsing each other, or noise. A real discovery needs follow-up from astronomers.
- The detector is a classic signal-search algorithm with a strength threshold, not a giant neural net. Want to level up? Train a classifier on the flagged dips.
- Found something interesting? Look it up on [ExoFOP](https://exofop.ipac.caltech.edu/tess/) and join [Planet Hunters TESS](https://www.zooniverse.org/projects/nora-dot-eisner/planet-hunters-tess).

Data: NASA TESS mission via MAST, TOI list from the NASA Exoplanet Archive. Tools: [lightkurve](https://github.com/lightkurve/lightkurve) (MIT).

Made by [@anshgotenks](https://instagram.com/anshgotenks).
