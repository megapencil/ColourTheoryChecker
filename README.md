# Colour Theory Checker

Scores how well an image, a live screen capture or a video clip follows solid colour theory, and tells you what to change. Built for motion design, real-time stage/LED visuals (Notch) and After Effects work, but it works on any still.

**Use it here: https://megapencil.github.io/ColourTheoryChecker/**

It's a single HTML file with no install, no build step and no server. Everything is analysed in your browser. Nothing is uploaded unless you ask for an AI critique.

## Getting a frame in

- **Open** an image or a video clip (MP4, WebM, H.264 MOV), drag one onto the page, or paste an image with Ctrl+V.
- **Capture window…** live-captures a window or screen, such as the Notch viewport or the AE comp panel, and re-scores it continuously (up to 5 times a second). Space freezes it.
- **Drag on the picture** to analyse just one area. Double-click or press R to go back to the full frame.

## The checks

| Check | What it looks at |
|---|---|
| Hue harmony | Whether the hues fit a recognised scheme: monochromatic, complementary, analogous, triadic and so on |
| Dominance (60·30·10) | One colour leading, one supporting, a little accent |
| Value structure | Whether it still reads in greyscale: lightness range, and gaps between the main colours |
| Saturation discipline | How much of the frame is fully saturated |
| Temperature balance | A clear warm or cool lead, with some counterpoint |
| Vibration clashes | Saturated opposite hues meeting at the same lightness, which buzz on screen |
| Colour-blind safety | Main colours that merge for protan, deutan or tritan viewers |
| Clipping (render) | Bright colours hitting a channel's maximum and shifting hue |

Each check scores 0–100 and they combine into an overall grade. **Biggest wins** lists the most useful fixes, naming the colours involved; hover a hex code to see where that colour is in the frame.

Turn on **? Help** on the Checks card, then hover any check for a full explanation: what it measures, how it's scored, which colours in your frame drove the score, and how to fix it.

## Intents

The **Intent** menu changes the targets and weighting: *Still / poster / key art*, *Dark stage / LED (Notch)*, *Cinematic grade* and *Broadcast / accessible*.

*Dark stage / LED* turns on **Black = canvas**: near-black is treated as the LED being off rather than as a colour in the design, so a mostly-black frame isn't penalised. The lit content is then judged on its own.

## Palette and highlights

The palette shows each colour's share of the frame and its role (dominant, secondary, supporting, highlight). **Highlights** are small colours that clearly pop: brighter, more saturated or a different hue from the colour behind them. Hover any swatch to isolate that colour on the picture.

Views under the picture: Source, Greyscale, Palette map, Highlights, Protan / Deutan / Tritan simulation, and Compare.

## Reference matching

Load a reference frame, a grade you like or a mood board, and get a match score plus specific steps to get closer: darker blacks, warmer midtones, a missing colour and so on. **Use this frame** turns the current frame into the reference.

## Video and timeline

Open a clip to get a timeline. **Scan clip** scores samples across the whole clip, draws a palette barcode with score and match lines, and flags sections that drift off the clip's palette, naming the colour responsible. Click or drag the timeline to scrub; **Export CSV** saves the per-sample scores.

## AI critique (optional)

**Critique this frame** sends the frame, and the reference if one is loaded, to Claude for a written critique.

- **With your Claude subscription (no API key):** click *1 · Copy frame*, paste it into the Claude app or claude.ai, then *2 · Copy prompt* and paste that too.
- **With an Anthropic API key:** click *API key* and paste it. The key is sent only to api.anthropic.com and, if *Remember* is ticked, saved in your browser's local storage, never in this repository. A critique costs roughly 2–5¢.

## Running it locally

Download `index.html` and open it in Chrome or Edge. Some features (window capture, copying images, saved settings) are more reliable on the hosted https version than from a local file.

## Browser support

Made for current Chrome and Edge. Window capture needs a browser that supports screen sharing.

## Licence

[MIT](LICENSE): free to use, change and share, including commercially, as long as the copyright notice is kept.
