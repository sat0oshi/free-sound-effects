---
name: free-sound-effects
description: Finds and places free CC0 sound effects (whooshes, risers, impacts, clicks, typing, cash, memes, cartoon, game voices) in a video, game, app or motion design. Use when a project needs SFX, sound design, a whoosh, a click, a notification or any short sound.
---

# Free Sound Effects

500 CC0 sounds. No credit, no account, commercial use included.

- Catalogue: `https://raw.githubusercontent.com/sat0oshi/free-sound-effects/main/sounds.json`
- A file: `https://raw.githubusercontent.com/sat0oshi/free-sound-effects/main/` + the `file` field

Each entry of `sounds` has `id`, `name`, `category`, `file`, `duration` (seconds), `hit` (seconds from the start to the loudest moment), `tags`, `source`, and often `description` and `use_for`.

## Steps

1. List the moments that need a sound: cuts, titles landing, things appearing, typing, clicks, numbers, jokes. Leave the others silent.
2. Load the catalogue and search `name`, `tags`, `use_for` and `category` for each moment. Check `duration` against the length of the movement.
3. Download only the files you picked.
4. Place each file so that its `hit` falls on the visual event: start time = event time - `hit`.
5. Mix. Files peak at -3 dBFS (soft versions at -9). Under a voice, lower them by 12 to 18 dB. Without a voice, 4 to 8 dB is enough.

```bash
ffmpeg -i video.mp4 -i whoosh-fast-hard.mp3 -filter_complex \
  "[1]adelay=2410:all=1,volume=-14dB[s];[0:a][s]amix=inputs=2:normalize=0[a]" \
  -map 0:v -map "[a]" -c:v copy out.mp4
```

## Good habits

- One sound per event. Two whooshes on the same cut make noise, not energy.
- Do not use the same file three times in a row: take a neighbour in the same category.
- A riser ends on its reveal: line up the end of the file with the cut.
- Memes (`meme`, `cartoon`) only when the scene is a joke.
