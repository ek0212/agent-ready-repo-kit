---
name: sketch-explainer-video
description: Turns an article, blog post, or written story into a roughly one-minute narrated MP4 with timed hand-drawn tablet-sketch animation, subtitles, camera moves, and a poster. Use when the user asks to "turn this article into an explainer video", "make a hand-drawn narrated animation", "create an iPad sketch explainer", or "make a one-minute animated summary". Do not use for editing existing video, cinemagraphs, slide decks, or photorealistic text-to-video.
---

# Sketch Explainer Video

Turn one written source into a short narrated film whose drawings land with the spoken ideas.

## Scope

Use for article-to-video explainers built from code: one illustrated page, timed draw-on strokes, subtitles, camera moves, narration, MP4, poster, and SRT.

Do not use for:

- Animating one still image. Use `cinemagraph-loop`.
- Editing or trimming existing video. Use `ffmpeg`.
- Spoken slide decks. Use `presentation-builder`.
- Photorealistic or character-driven generation. Use a video model.

## Defaults

- Duration: 55 to 70 seconds.
- Canvas: 1920x1080 at 24 fps.
- Look: light, pastel, cutesy, hand-drawn tablet sketch.
- Voice: distinctive woman's voice, `en-IE-EmilyNeural`, pitch `+4Hz`, rate `+8%`.
- Audio: narration only. No music, foley, or room tone.
- Structure: about nine narration lines and six to nine visual beats.
- Deliverables: MP4, poster JPG, and English SRT.
- Film credits: no creator, renderer, model, style-name, or `Eve Kazarian` text inside the film.
- Delivery attribution: include visible `Eve Kazarian` in the handoff message or companion manifest.

Ask only when the source, target duration, audience, or output folder is missing.

## Requirements

- `ffmpeg`.
- Python environment with `edge-tts`.
- Node.js.
- A local clone of `lemomo-ai/lemo-opuscar`, called `LIB`.
- On Windows, Git Bash for `mux.sh`.

Read [references/render-pipeline.md](references/render-pipeline.md) before building.

## Workflow

### Step 1: Ground The Story

Read the complete source. Extract:

- One question or tension.
- One core answer.
- Three to six supporting facts.
- Concrete examples, numbers, costs, or calls to action.
- Claims that need attribution or careful wording.

Do not invent facts. Keep source links outside the film unless the user wants them shown.

### Step 2: Write Treatment And Voice

Create `TREATMENT.md` with:

- Logline.
- Three candidate arcs.
- Chosen arc and reason.
- Page plan.
- Beat sheet with timestamps.
- Shot list and camera moves.
- Final voice script.

Write about nine short narration lines. Target 115 to 145 words and 55 to 70 seconds after synthesis. One line should carry one idea. Let the final line state value, cost, action, or conclusion.

### Step 3: Synthesize Narration

Create `voice.py`:

- One stable ID per line.
- One WAV per line at 48 kHz mono.
- Retry transient TTS failures.
- Measure each WAV duration.
- Write `audio/lines.json` with ID, text, and duration.

Use the default voice unless the user requests another. Never claim a voice identity beyond the service voice name.

### Step 4: Build Cues And Subtitles

Create `tools/cues.py`:

- Assign each narration line a film start time.
- Split long subtitle lines at a natural phrase.
- Write `audio/cues.json`.
- Write `subtitles_en.srt`.
- Hold each cue for at least `max(1.8 seconds, spoken duration + 0.6 seconds)`.

Keep subtitles outside the main drawing area. Use one readable line when possible.

### Step 5: Design The Page

Create a single illustrated page with:

- One simple drawing per idea.
- Short labels, not text walls.
- Pastel fills, graphite lines, cream paper, and restrained color.
- Timed strokes, fills, and lettering that land on the related narration.
- A final full-page view that resolves the opening question.

Create multiple layout options before committing when the composition is unclear.

### Step 6: Animate Camera And Strokes

Create `tools/page.js` and assemble `index.html` from the renderer's current tablet-sketch primitives.

- Use pans, pushes, punch-ins, pinch-outs, and stylus-follow moves.
- Avoid fades between drawings.
- Give each camera move time to settle.
- Hold important text long enough to read.
- Give long URLs or dense labels about four seconds or more.
- Keep all camera positions inside the page bounds.

### Step 7: Render Picture

From `LIB`, run:

1. `events.mjs` to build page events.
2. `video.mjs` at 24 fps.
3. Use two workers by default.

Expect a one-minute 1080p render to take several minutes. Do not treat render time as failure.

### Step 8: Mix Narration Only

Create `mix.py` with narration-only mode enabled:

- Place each WAV at the cue start.
- Output stereo `out/mix.wav`.
- Add no music, foley, or room tone.
- Preserve true silence between spoken lines.

Run `ffmpeg` `silencedetect` on the mix. Silent gaps should be near the noise floor, roughly -90 dB.

### Step 9: Mux And Verify

Use the renderer's `mux.sh` from Git Bash on Windows. Target:

- Integrated loudness near -14 LUFS.
- True peak at or below -1 dBFS.
- H.264 MP4 at 24 fps.

Run `readcheck.mjs`. Fix failures by retiming text, drawings, subtitles, and camera holds. Do not shorten required text merely to pass.

Render a clean still near the final frame and convert it to `poster.jpg`.

## Verification

- MP4 opens and plays from start to finish.
- Duration is within agreed range.
- Narration matches source facts.
- No music, foley, room tone, or unintended hiss.
- Subtitles match narration and SRT timestamps.
- Readcheck passes.
- On-screen text is readable at normal playback speed.
- Camera never clips important content.
- Drawings and narration land together.
- Final loudness and peak meet targets.
- Poster represents the final film.
- No creator, renderer, model, or style credit appears inside film frames.

## Fallbacks

- Source is too long: extract one argument and list omitted sections.
- Narration exceeds 70 seconds: tighten repetition before increasing speed.
- TTS unavailable: request user-recorded WAV files with matching IDs.
- Renderer unavailable: create treatment, script, cue sheet, and SRT, then stop.
- Readcheck keeps failing: lengthen holds or split text into sequential cues.
- Text cannot fit: simplify labels while preserving meaning; keep full wording in narration or SRT.

## Output

Return:

- `out/{name}.mp4`
- `poster.jpg`
- `subtitles_en.srt`
- `TREATMENT.md`
- Verification results and known limits
- Visible `Eve Kazarian` attribution in the delivery message, not burned into the film

## Attribution

This skill was made by Eve Kazarian.
