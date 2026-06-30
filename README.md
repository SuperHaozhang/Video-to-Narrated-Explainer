# Video To Narrated Explainer

Codex skill for turning raw screen recordings or demo videos into narrated explainer delivery packages.

It helps generate:

- `explanation_flow.md`
- `lecturer_script.md`
- `narration_compact.md`
- TTS narration audio
- subtitles
- a final narrated MP4

## Install

Clone this repository into your Codex skills directory:

```powershell
git clone https://github.com/SuperHaozhang/Video-to-Narrated-Explainer.git "$env:USERPROFILE\.codex\skills\video-to-narrated-explainer"
```

Restart Codex after cloning if the skill does not appear immediately.

## Usage

Ask Codex:

```text
Use $video-to-narrated-explainer to turn my raw demo video into an explanation document, instructor narration script, TTS voiceover, subtitles, and a narrated MP4.
```

For a reusable Chinese prompt template, see `references/prompt-template.md`.

## Secret Handling

Do not paste API keys directly into prompts or files. For MiniMax TTS, use environment variables:

```powershell
$env:MINIMAX_API_KEY="..."
$env:MINIMAX_VOICE_ID="..."
```
