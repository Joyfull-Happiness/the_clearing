# The Clearing

A calm 8-bit walk through a forest, nine questions deep. Players pick a money pain point, then answer one question at a time. Each answer moves their walker deeper into the forest, which gets brighter with every step, until the light opens onto a mountain prairie where they make an action plan.

**Play it:** https://joyfull-happiness.github.io/the_clearing/

Best played on a phone turned sideways (landscape).

## What's inside

| Path | What it is |
|---|---|
| `index.html` | The whole game: layout, styles, questions and game code |
| `images/scene-01.webp` … `scene-10.webp` | The ten scenes, darkest to brightest (scene 10 is the prairie ending) |
| `audio/` | Background music, footsteps, night forest, daytime birds and the creek |

## Running it locally

Open the folder with any simple web server, for example:

```bash
npx serve .
```

Then visit the address it prints. (Opening `index.html` directly works too, but browsers block the sound files when a page is opened as a file.)

## Notes

- Everything runs in the browser. Points, purchases, keepsakes, streaks and saved walks are stored on the player's device for now. The code has spots marked `LATER` for when a database is connected.
- The questions live in one data list at the top of the game code, shaped like the future SQL tables (`topics`, `situations`, `questions`).
- Fonts load from Google Fonts.
