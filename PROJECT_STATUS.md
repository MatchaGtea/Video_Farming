# Video_Farming Project Status

Last updated: 2026-06-01

## Project Goal

Video_Farming is a light clone and extension of MoneyPrinterTurbo focused on
AI-assisted short video generation. The goal is to make it easier to create
repeatable short-form videos with generated scripts, voice narration, subtitles,
stock or local video materials, background music, and a reusable character
narrator.

Upstream project: <https://github.com/harry0703/MoneyPrinterTurbo>

Current GitHub repository: <https://github.com/MatchaGtea/Video_Farming>

## Current Plan

1. Keep the upstream MoneyPrinterTurbo workflow stable.
2. Add Video_Farming-specific documentation and setup notes.
3. Improve Thai subtitle rendering so long Thai text does not cover the whole
   screen.
4. Add a cute cartoon character narrator as a reusable brand mascot.
5. Keep the first character version simple: 2D PNG sprites, keyword-based pose
   switching, and no lip-sync yet.
6. Continue improving the Web UI so non-technical users can adjust video style,
   subtitles, and character behavior without editing code.

## Completed Work

### Repository Setup

- Cloned MoneyPrinterTurbo into `/Users/matcha/Video_Farming`.
- Created the public GitHub repository `MatchaGtea/Video_Farming`.
- Added `upstream` remote pointing to the original MoneyPrinterTurbo repository.
- Disabled push access to `upstream` locally to avoid accidental upstream pushes.
- Installed local runtime tools:
  - `uv`
  - ImageMagick
- Installed Python dependencies with:

```sh
uv sync --frozen
```

### Documentation

- Added `VIDEO_FARMING_GUIDE.md`.
- Added setup, usage, customization, and update instructions.
- Linked the guide from the existing README files.

### Subtitle Fix

- Fixed the issue where Thai subtitle text could be generated as one long cue
  and cover the entire video.
- Added automatic splitting for long subtitle cues.
- Added Thai-aware safeguards to avoid splitting some vowel/mark combinations
  incorrectly.
- Added tests for long Thai subtitles.

Latest related commit:

```text
4788125 Split long subtitle cues
```

### Character Narrator

- Added a built-in cute cartoon Video_Farming mascot.
- Added five transparent PNG poses:
  - `neutral`
  - `explain`
  - `point`
  - `surprise`
  - `happy`
- Added Web UI controls for:
  - enabling/disabling the character narrator
  - selecting position
  - adjusting character size
- Added keyword-based pose selection using subtitle/script text.
- Added character overlay during final video rendering.
- Added tests for pose selection and subtitle-safe character positioning.

Latest related commit:

```text
83c79bb Add character narrator overlay
```

## What Works Now

The project can currently:

- Generate short videos from a topic or script.
- Generate or accept video keywords.
- Use Pexels, Pixabay, or local materials as video sources.
- Generate voice narration through supported TTS providers.
- Add background music.
- Add subtitles with improved long-text handling.
- Render Thai subtitle text without placing the whole script on screen at once.
- Add the built-in cute cartoon character narrator.
- Switch character poses automatically using keyword rules.
- Render a final video with:
  - background video
  - voice narration
  - optional background music
  - subtitles
  - optional character narrator

The Web UI runs locally at:

```text
http://127.0.0.1:8501
```

## How To Use The Character Narrator

1. Open the Web UI.
2. Fill in the video subject, script, or keywords.
3. Open the **Character Narrator** section.
4. Enable **Character Narrator**.
5. Choose the character position.
6. Adjust character size if needed.
7. Generate the video.

The first version uses keyword rules:

- facts, numbers, years, and codes use `point`
- explanation phrases use `explain`
- surprising or interesting phrases use `surprise`
- first and last segments use `happy`
- fallback segments use `neutral`

## Current Limitations

- Character narrator is a 2D overlay, not a lip-sync avatar.
- Character poses are chosen with keyword rules, not full AI scene analysis.
- Only one built-in character preset exists right now.
- Character assets are PNG sprites, so animation is limited to simple motion.
- The character does not yet react to audio intensity or voice timing beyond
  subtitle cue timing.
- The Web UI does not yet support uploading custom character presets.
- Some generated stock videos may not match the topic perfectly because they
  depend on search results from Pexels/Pixabay.

## Suggested Next Updates

### Short Term

- Add more character presets.
- Add more poses for the current mascot.
- Add a Web UI selector for reaction mode:
  - keyword rules
  - timed rotation
  - fixed pose
- Add a preview image for each character preset.
- Add safer default subtitle styling for Thai videos.

### Medium Term

- Add custom character upload support.
- Add per-video character style presets.
- Add scene tags from the generated script.
- Add better Thai word segmentation for subtitles.
- Add a small asset manager for fonts, songs, local videos, and characters.

### Long Term

- Add lip-sync support.
- Add animated character loops.
- Add automatic intro/outro templates.
- Add brand kits for repeatable channels.
- Add multi-character storytelling.

## Verification Performed

Tests run:

```sh
uv run python -m unittest test.services.test_video test.services.test_subtitle
```

Result:

```text
OK
```

Smoke render created:

```text
storage/tasks/a68e3270-9177-4246-b68d-f1b11b500fd3/final-1-character.mp4
```

## Maintenance Notes

- `config.toml` is local and ignored by Git because it contains API keys.
- Keep public project notes in this file or `VIDEO_FARMING_GUIDE.md`.
- Keep implementation changes committed and pushed to:

```text
https://github.com/MatchaGtea/Video_Farming
```

- To pull upstream MoneyPrinterTurbo changes later:

```sh
git fetch upstream
git merge --allow-unrelated-histories upstream/main
```

Use care when merging because this repository was published as a clean
single-commit import.
