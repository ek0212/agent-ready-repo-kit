# Render Pipeline

## Project Contract

```text
film/
  TREATMENT.md
  build.sh
  voice.py
  mix.py
  index.html
  tools/
    cues.py
    page.js
    assemble.py
  audio/
    lines.json
    cues.json
    vo_{id}.wav
  out/
    video.mp4
    mix.wav
    {name}.mp4
    readcheck.txt
  stills/
  subtitles_en.srt
  poster.jpg
```

Do not commit generated WAV files, fonts, glyph caches, rendered frames, MP4 files, or posters to a skill repository.

## Build Order

Run commands from the renderer library root:

```sh
export LIB=/path/to/lemo-opuscar
export PYTHONIOENCODING=utf-8
PY="$LIB/.venv/Scripts/python.exe"
[ -x "$PY" ] || PY="$LIB/.venv/bin/python"

"$PY" /path/to/film/voice.py "$(command -v ffmpeg)"
"$PY" /path/to/film/tools/cues.py
node core/render/events.mjs /path/to/film
node core/render/video.mjs /path/to/film --fps 24 --workers 2 --out /path/to/film/out/video.mp4
"$PY" /path/to/film/mix.py
sh core/render/mux.sh /path/to/film/out/video.mp4 /path/to/film/out/mix.wav /path/to/film/out/final.mp4 24 1
node core/render/readcheck.mjs /path/to/film > /path/to/film/out/readcheck.txt
node core/render/still.mjs /path/to/film 65.8 --q clean=1 --out /path/to/film/stills
ffmpeg -v error -y -i /path/to/film/stills/t_65.8.jpg -q:v 3 /path/to/film/poster.jpg
```

On Windows, run `mux.sh` with Git Bash `sh`.

## Audio Checks

Verify narration-only silence:

```sh
ffmpeg -i out/mix.wav -af silencedetect=noise=-80dB:d=0.25 -f null -
```

The reported gaps should be true silence near the file noise floor. Inspect unexpected sound between lines.

## Reading-Time Fixes

When `readcheck.mjs` fails:

1. Find the failing text event and camera shot.
2. Increase the text hold in `page.js` or generated `index.html`.
3. Delay the next drawing or camera move.
4. Split long text into sequential cues when the meaning remains intact.
5. Regenerate events and video.
6. Rerun readcheck.

Do not delete required text merely to pass.

## Source And License

Renderer: [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar)

Inspected local revision: `439b98af08b04400f8fd8a8dd19cd773c0c96532`.

The renderer applies different licenses by file. Its code under `core/` is MIT-licensed. Markdown documentation is CC BY-NC 4.0. Demo films and project-created pictures are generally CC BY 4.0, with third-party exceptions. Voice tracks follow their TTS service terms. Read the renderer's `LICENSE`, `REUSE.toml`, and each selected style's credits before reuse.
