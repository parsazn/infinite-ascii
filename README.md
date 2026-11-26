# ∞ ASCII

An infinite, scroll-driven ASCII art painting for the browser.

Scroll down to travel through the scenes. Scroll up to rewind them, frame for frame.

**Live:** https://parsazn.github.io/infinite-ascii/

## Scenes

1. **Moonlit sea**: sailboat, lighthouse beam, moon path, shooting stars
2. **Sunset forest**: striped sun, swaying trees, fog, fireflies, birds
3. **Sakura**: Mt. Fuji in the lake, cherry tree, falling petals, torii gate
4. **Neon rain**: parallax skyline, neon signs, cars, rain, wet street
5. **Aurora**: glowing curtains, snowy peaks, pines, frozen lake mirror
6. **Deep sea**: light rays, kelp, coral, fish, jellyfish, bubbles
7. **Cosmos**: nebula, ringed planet, orbiting moon, comet, UFO
8. **Dreams**: five abstract patterns (ripples, plasma, spiral, warp, waves)

Each scene melts into the next, and the cycle loops forever.

## How it works

- One file, `index.html`, with no dependencies and no build step.
- Scroll position is the clock: `t = scrollY / 120`, so every frame is deterministic.
- Each cell gets a character, a text colour and a background colour.
- Rendering goes glyph atlas → per-cell tint → painted background + soft bloom on a canvas.

## Buttons

- **palette**: full colour, or one of five single-colour themes
- **save view**: download the current screen as plain text

## Run locally

Open `index.html` in a browser, or serve it:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```
