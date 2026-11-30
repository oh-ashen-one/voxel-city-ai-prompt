# voxel city ai prompt

the exact prompt we gave 4 ai coding models to build a self-building voxel city.

![one frame from the four-model voxel city compare](assets/preview.jpg)

this is not ai video. each strip is real `game.html` that model wrote with three.js, recorded frame by frame.

## quick start

1. make an empty folder and put `PROMPT.md` and `shot.py` in it.
2. paste the contents of `PROMPT.md` into claude code, openai codex, gemini cli, or agy. don't add extra instructions. let it write `game.html`.
3. open `game.html` in a browser, or run the checker the prompt tells the model to use:

```bash
pip install playwright
playwright install chrome
python shot.py 0 3 6 8 10 11.9
```

that drops stills into `shots/` at 0s, 3s, 6s, 8s, 10s, and 11.9s.

## how the compare was made

every model got the same `PROMPT.md`, byte for byte, in its own empty folder. nobody edited the city's code after.

each model had to expose `window.setTime(t)` so the same time always gives the same picture. we recorded each unedited `game.html` in headless chrome (swiftshader) at 1080×360, 30 fps, 12 seconds (360 frames), by calling `setTime(i/30)` for every frame.

the vertical cut stacks four strips in a 1080×1920 frame with 240px black bars top and bottom. price is that run's real tokens times the lab's published api list rates (including cache reads). time is wall clock from start to finish. if a run has no token log, we leave the price off. we never invent a number.

layout and the idea of publishing the prompt + `shot.py` come from [tinkerwise's city builds guide](https://tinkerwiseai.com/guide-city-builds). this is our run of that format, not their cities.

## this cut

four gemini 4 models, all high effort, started together on nov 30, 2026 (america/new_york). top to bottom:

| strip | model | time | price |
|---|---|---|---|
| 1 | gemini-4-hydrogen-high | 13m 18s | $1.51 |
| 2 | gemini-4-argon-high | 16m 30s | $1.33 |
| 3 | gemini-4-carbon-high | 41m 03s | $2.62 |
| 4 | gemini-4-neon-high | 17m 25s | $2.87 |

prices are api-equivalent from each run's token log × google's published list rates that day (argon/carbon used the intro rates of $2 / $10 per 1M tokens, which ran through nov 30). they are not a share of a monthly plan.

## what's in this repo

- `PROMPT.md` — the prompt, unchanged
- `shot.py` — the checker the prompt tells the model to run
- `assets/preview.jpg` — one frame from the compare, at 6s

## about me

i'm ashen. i make ai model compare shorts and other ai videos.

- x: [@ashen_one](https://x.com/ashen_one)
- instagram: [@ASHENONEBOT](https://www.instagram.com/ASHENONEBOT)
- twitch: [ashenonebott](https://www.twitch.tv/ashenonebott)
- tiktok: [@ashenbot](https://www.tiktok.com/@ashenbot)
- clip farm: [clipfarm.com](https://clipfarm.com)

## license

mit. take the prompt, run it, post your city.
