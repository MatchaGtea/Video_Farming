# Video_Farming Guide

Video_Farming is this repository's working name for a light clone of
MoneyPrinterTurbo. The upstream app generates short videos from a topic or
script by combining AI-written copy, stock or local video materials, voice,
subtitles, and background music.

Upstream project: https://github.com/harry0703/MoneyPrinterTurbo

## 1. Install The Local Tools

On this Mac, use Homebrew for the two tools the app expects for local setup:

```sh
brew install uv imagemagick
```

If you prefer Docker, install Docker Desktop instead and use the Docker section
below.

## 2. Create Your Config

Create a private local config file:

```sh
cp config.example.toml config.toml
```

Do not commit `config.toml`; it is ignored by Git because it will contain API
keys.

Open `config.toml` and set these values first:

```toml
[app]
video_source = "pexels"
pexels_api_keys = ["YOUR_PEXELS_API_KEY"]
llm_provider = "openai"
openai_api_key = "YOUR_OPENAI_API_KEY"
openai_model_name = "gpt-4o-mini"
subtitle_provider = "edge"
```

You can also use `pixabay` for `video_source`, or switch `llm_provider` to one
of the providers already listed in `config.example.toml`, such as `gemini`,
`qwen`, `deepseek`, `ollama`, `aihubmix`, `litellm`, or `minimax`.

## 3. Install Python Dependencies

Use Python 3.11 and the locked dependency set:

```sh
uv python install 3.11
uv sync --frozen
```

## 4. Run The Web UI

From the repository root:

```sh
uv run streamlit run ./webui/Main.py --browser.gatherUsageStats=False
```

Open:

```text
http://127.0.0.1:8501
```

Alternative:

```sh
sh webui.sh
```

`webui.sh` automatically uses the project virtual environment, `uv`, or a
system `streamlit` install, and it will move to another port between 8501 and
8599 if 8501 is busy.

## 5. Run The API

From the repository root:

```sh
uv run python main.py
```

Open the API docs:

```text
http://127.0.0.1:8080/docs
```

## 6. Docker Option

If Docker Desktop is installed:

```sh
cp config.example.toml config.toml
docker compose up
```

Web UI:

```text
http://127.0.0.1:8501
```

API docs:

```text
http://127.0.0.1:8080/docs
```

## 7. How To Generate A Video

1. Start the Web UI.
2. Enter a topic or paste your own script.
3. Choose video orientation, language, voice, subtitle settings, and music.
4. Generate one or more videos.
5. Download the final video from the Web UI output.

For best first results, start with a short specific topic, for example:

```text
5 simple habits for better sleep
```

## 8. How To Adjust The Project

- Video source: change `video_source`, `pexels_api_keys`, or
  `pixabay_api_keys` in `config.toml`.
- AI model: change `llm_provider` and the matching API key/model settings.
- Voice: choose a voice in the Web UI; see `docs/voice-list.txt` for supported
  voices.
- Subtitles: set `subtitle_provider = "edge"` for fast subtitles,
  `subtitle_provider = "whisper"` for local Whisper subtitles, or leave it
  empty to skip subtitles.
- Fonts: add subtitle fonts to `resource/fonts`.
- Music: add background tracks to `resource/songs`.
- Local video materials: use the app's local-material workflow instead of
  Pexels/Pixabay when you want full control over footage.
- Output shape: use portrait `1080x1920` for Shorts/Reels/TikTok, or landscape
  `1920x1080` for YouTube-style videos.
- Character narrator: enable **Character Narrator** in the Web UI to add the
  built-in cute cartoon Video_Farming host. The first version uses keyword
  rules to switch poses such as happy, point, explain, and surprise.

## 9. Keep Your Clone Updated

This repo should keep `origin` pointing to your GitHub repo and `upstream`
pointing to the original project.

```sh
git remote -v
git fetch upstream
git merge upstream/main
git push origin main
```

If this repository was published as a single-commit import, the first upstream
merge may need:

```sh
git merge --allow-unrelated-histories upstream/main
```

After that first merge connects the histories, future upstream merges can use
the normal `git merge upstream/main` command. Resolve conflicts carefully if
upstream changes the same docs or config files you customized.

## 10. Common Fixes

- Missing `uv`: run `brew install uv`.
- Missing ImageMagick: run `brew install imagemagick`.
- Missing FFmpeg: the app usually downloads it automatically; if not, install
  FFmpeg and set `ffmpeg_path` in `config.toml`.
- Port already used: run `sh webui.sh`; it can pick the next available WebUI
  port automatically.
- Bad API key or no stock video results: confirm the API key in `config.toml`
  and try a simpler topic.
