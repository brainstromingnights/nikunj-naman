# Nikunj Naman

My personal website. My portrait builds itself out of thousands of 3D blocks, then the same blocks fly apart and rebuild into an @ sign when you scroll down to my links.

It's one HTML file, with no frameworks, no libraries and no build step.

## What it does

- **Block portrait:** a photo turned into 3D blocks that tilt with your cursor and rise up under it
- **Shoot button:** flashes, bursts the portrait and changes the colour of the whole site (Acid, Tungsten, Ice, Purple)
- **Links that spell themselves:** hover over a social link and the blocks form IG, X or GH
- **Fits any screen:** separate layouts for computers and phones
- **Adjusts to the device:** lowers its own detail on slow devices, and slows down when nothing is moving
- **Accessible:** respects the "reduce motion" setting, and shows a still portrait if the browser has no WebGL 2

## Run it

Download `index.html` and open it in a browser. That's all.

## How it works

- The photo is cut out and stored as a small 260 x 150 image. Each pixel holds the brightness, outline and depth of one block.
- WebGL 2 draws all the blocks together in a single call, with only the three sides that face you.
- The grid behind the portrait splits into smaller squares near its outline. This is worked out once for each shape, not on every frame.

## Change things

Everything is inside `index.html`:

| To change | Look for |
| --- | --- |
| Colours | `FILMS` |
| Camera icons | `ICONS` |
| Class and batch, which update on 1 April 2027 | `new Date(2027,3,1)` |
| Intro text | `class="what ui"` |
| Social links | `id="links"` |

## Credits

The typeface is [Departure Mono](https://departuremono.com) by Helena Zhang.

The portrait is a photo of me, so please don't reuse it.

## Find me

[Instagram](https://www.instagram.com/n1kunjxd/) | [X](https://x.com/n1kunjxd) | [GitHub](https://github.com/brainstromingnights)
