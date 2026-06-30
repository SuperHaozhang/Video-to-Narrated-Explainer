---
name: video-to-narrated-explainer
description: Create narrated explainer videos from raw screen recordings or demo videos. Use when asked to analyze a video, generate a video explanation flow document, write an instructor voiceover script, create MiniMax or other TTS narration, cut or accelerate waiting/repetitive capture/log segments, add subtitles, and export a final narrated MP4 for training, product demos, AI demos, or customer delivery.
---

# Video To Narrated Explainer

## Goal

Turn a raw demo video or screen recording into a polished narrated delivery package:

- A concise video explanation flow document
- An instructor narration script
- A compact TTS-ready voiceover script
- A generated narration audio file
- Subtitles
- A final MP4 with narration, subtitles, and edited pacing

## Inputs

Require a source video path. If the user does not provide an output folder, create one under the current workspace, such as `outputs/<video-name>_narrated`.

Use optional context when available:

- Business background or product name
- Target audience
- Narration style
- Target duration
- TTS provider, API key, voice ID, and language preference

Ask a question only when the source video is missing or inaccessible. Otherwise make conservative assumptions and proceed.

## Secret Handling

Never write API keys, bearer tokens, or voice service secrets into scripts, Markdown, subtitles, logs, or final deliverables.

For MiniMax TTS, prefer environment variables:

```powershell
$env:MINIMAX_API_KEY="..."
$env:MINIMAX_VOICE_ID="..."
```

Read them in scripts with `os.environ`. Redact keys in errors. Before finishing, search generated text files for obvious secret patterns if a key was provided.

## Workflow

### 1. Inspect The Video

Use `ffprobe` to capture duration, streams, frame rate, resolution, and audio presence.

Use `ffmpeg` audio detection when needed:

```bash
ffmpeg -i input.mp4 -af volumedetect -f null -
```

If original audio is silent or near silent, treat the video as a visual-only screen recording.

### 2. Build A Visual Timeline

Extract keyframes or a contact sheet every 5-10 seconds. For dense UI recordings, inspect additional frames around scene changes.

Identify:

- Opening screen and topic
- Input files or setup steps
- Core operation steps
- Waiting/loading/batch/log sections
- Result screens, exports, reports, spreadsheets, or documents
- Popups, blank pauses, and irrelevant transitions

Create a rough timecoded timeline before writing scripts.

### 3. Write The Explanation Flow Document

Create `explanation_flow.md` with these sections:

- Video theme
- Applicable scenario
- Target audience
- Key pain point
- Operation flow
- Output result
- Editing notes for speed-up, cuts, or skips

Keep it concise and practical. The document should let someone understand the video without watching the full recording.

### 4. Write The Instructor Narration Script

Create `lecturer_script.md` with a natural teaching voice. Cover:

- Scene introduction
- Target users
- Business pain point
- Practice case
- Operation process
- Result interpretation
- Implementation goal and value

Do not narrate every visible UI label. Explain why each operation matters and how the result is used.

### 5. Prepare TTS Narration

Create `narration_compact.md` from the instructor script.

Rules:

- Use short spoken sentences.
- Match paragraphs to visual scenes.
- Summarize long capture, scraping, matching, loading, or command-line logs in one sentence.
- Keep result pages slower and more explanatory.

### 6. Generate Voiceover

Use the user-requested TTS provider. For MiniMax:

- Prefer `https://api.minimaxi.com`.
- If an older `api.minimax.io` endpoint returns an interface-not-found or `2049` style error, switch to the newer domain.
- Use the supplied `voice_id` only through environment variables or temporary process memory.
- Save generated audio as `audio/narration.mp3` or the provider's best supported format.

Check the audio duration before final editing.

### 7. Plan The Edit

Build a clip plan that maps narration sections to source video ranges.

Preserve:

- Tool or product entry point
- Key input/configuration screens
- Run/start action
- A short proof of automated processing
- Result export and final deliverables

Speed up or remove:

- Long waiting
- Repeated logs
- Batch processing with no new visual information
- Blank pauses
- Loading screens
- Popups that obscure the useful screen

Typical pacing:

- Normal explanation: `1.0x`
- Short waits: `1.5x-2.5x`
- Long logs or scraping: `4x-10x`
- Empty gaps: cut
- Important result screens: keep normal speed or briefly freeze

### 8. Compose The Final Video

Use `ffmpeg` or a task-specific Python script to:

- Trim and speed-adjust source clips
- Concatenate edited clips
- Add narration audio
- Generate and burn or mux subtitles
- Export H.264/AAC MP4

Prefer an output layout like:

```text
outputs/<demo-name>/
  inputs/
    explanation_flow.md
    lecturer_script.md
    narration_compact.md
  audio/
    narration.mp3
  subtitles/
    narration.srt
  video/
    <demo-name>_narrated.mp4
  qa/
    frames/
    ffprobe_final.json
```

### 9. Quality Check

Before final response:

- Verify final MP4 plays and has video plus audio streams.
- Compare final duration with narration duration.
- Extract several QA frames and inspect subtitle placement.
- Confirm long waits/logs were accelerated or removed.
- Confirm key result screens remain readable.
- Confirm no API key was written to generated text files.

## Subtitle Guidelines

For Chinese screen recordings:

- Use concise Chinese subtitles.
- Keep each subtitle to roughly 16-28 Chinese characters when possible.
- Use one or two lines only.
- Avoid covering buttons, tables, export results, or terminal status that matter.
- Add outline or shadow for readability.

## Reference Template

When the user asks for a reusable prompt document, a client-facing process, or a Chinese master prompt, read `references/prompt-template.md` and adapt it to the task.

## Final Response

Return the important paths and a short note about what was edited:

- Explanation flow document
- Instructor narration script
- Compact narration script
- Audio file
- Final MP4
- Any verification that could not be completed

Mention secret handling briefly if an API key was involved.
