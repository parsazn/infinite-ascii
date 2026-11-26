# ∞ ASCII

An infinite, scroll-driven ASCII art painting for the browser.

Scroll down to travel through the scenes. Scroll up to rewind them, frame for frame.

**Live:** https://parsazn.github.io/infinite-ascii/

## Story: The Samurai's Search

The scroll opens with a short story in five chapters. The words type themselves in as you scroll.

1. **Sunset**: old Kenji puts on his straw hat. His son Haru left at dawn and never came home.
2. **Cherry hills**: Kenji calls his son's name and finds Haru's wooden sword under the old tree.
3. **The town**: in the night rain, a noodle cook says the boy took a boat to the sea.
4. **The crossing**: Kenji sails all night, guided by the lighthouse and the moon.
5. **Home**: on the far shore a red kite is dancing. Haru only wanted to see the sea. Kenji laughs, and they walk home together.

After "The End", the world goes on.

## Second page: The Last Oath (black and white)

**Live:** https://parsazn.github.io/infinite-ascii/tragedy.html

A tragedy told in ink, strictly black and white. The **ink** button switches between white ink on night and black ink on paper.

1. **Ash**: the castle burns on the night of the first snow. Ren, the last samurai of Lord Asano, swears to find the traitor.
2. **Seven winters**: he walks the bamboo roads. He forgets his own face and keeps only the oath.
3. **Bridge of rain**: in a large sword-raised stance beside a brush kanji 侍, Ren meets the traitor. It is his brother, Daisuke.
4. **One cut**: "Brother, our lord was cruel. I set us free." The world goes white. Daisuke falls into the snow.
5. **The old pine**: Ren buries his brother, his sword planted in the snow. He kept his oath, and lost everything it was meant to protect. 終.

After the end, the snow keeps falling through the empty scenes.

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
