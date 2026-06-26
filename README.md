# Projects

A curated index of my open source work.

## AI & LLM

| Project | Stack | Description |
|---------|-------|-------------|
| [aiq](https://github.com/dev-ansung/aiq) | Python | Background task queue for LLM pipelines; chains prompt outputs as conversation history across sequential calls |
| [an-llm](https://github.com/dev-ansung/an-llm) | React, TypeScript | LLM chat client compiled to a single offline-capable HTML file with SSE streaming; no backend required |
| [StreamScribe](https://github.com/dev-ansung/StreamScribe) | Python, Whisper | Real-time YouTube transcription pipeline streaming audio chunks over HTTP range requests without full download |
| [vigilante](https://github.com/dev-ansung/vigilante) | Python, FastAPI | Multi-modal threat detection (visual + audio + OCR) over live video streams via a containerized FastAPI backend |

## Developer Tools

| Project | Stack | Description |
|---------|-------|-------------|
| [git-writer](https://github.com/dev-ansung/git-writer) | Python, React | Visual git history editor that replaces `git rebase -i` with a structured web UI for safe bulk rewrites |
| [stream-fetch](https://github.com/dev-ansung/stream-fetch) | Python, ffmpeg | HLS downloader fetching only segments covering a time range, not the full stream; ships as a `uvx` CLI |
| [simple-media-server](https://github.com/dev-ansung/simple-media-server) | Python, Caddy, ffmpeg | Zero-config media server; Caddy serves cached seek-bar sprites, falling back to a Python ffmpeg worker |
| [comfyui-downloader](https://github.com/dev-ansung/comfyui-downloader) | Python | Parallel model downloader for ComfyUI resolving a JSON manifest into correct subdirectories; runs via `uvx` |
| [youtube-comment-fetcher](https://github.com/dev-ansung/youtube-comment-fetcher) | Python | Fetches YouTube comments without an API key by reverse-engineering the internal AJAX API; pipe-friendly output |
| [webp_python](https://github.com/dev-ansung/webp_python) | Python, ffmpeg | Multi-threaded WebP→MP4 converter reading per-frame durations from the container for lossless timing |
| [zillow-scraper](https://github.com/dev-ansung/zillow-scraper) | Python, SeleniumBase | Zillow extraction engine using UndetectedChromeDriver to bypass TLS fingerprinting and lazy-load DOM |

## Mobile (Android)

| Project | Stack | Description |
|---------|-------|-------------|
| [Universal Translator](https://github.com/dev-ansung/OfflineInstantLLMUniversalTranslator) | Kotlin, Gemini Nano | Offline on-device translator for 100+ languages; Kotlin state machine coordinates model init, audio, and playback |
| [Dino](https://github.com/dev-ansung/Dino) | Kotlin, ML Kit | On-device image analysis using Gemini Nano with swappable expert personas; no data leaves the device |
| [NanoPet](https://github.com/dev-ansung/NanoPet) | Kotlin | Android virtual pet app |

## Web & Browser Extensions

| Project | Stack | Description |
|---------|-------|-------------|
| [WebVideoEnhancer](https://github.com/dev-ansung/WebVideoEnhancer) | TypeScript | Userscript/extension wrapping HTML5 video with precision playback controls for language learning and accessibility |
| [chrome-edge-tts](https://github.com/dev-ansung/chrome-edge-tts) | JavaScript | Chrome extension piping selected text to Microsoft Edge TTS via a background service worker; no API key needed |
| [better-video-fit-chrome-extension](https://github.com/dev-ansung/better-video-fit-chrome-extension) | JavaScript | Chrome extension toggling video fit modes (contain/cover/fill) for ultrawide monitors |
| [Userscripts](https://github.com/dev-ansung/Userscripts) | JavaScript | Collection of browser userscripts for workflow automation and site enhancement |
| [subtitlecat_iina_plugin](https://github.com/dev-ansung/subtitlecat_iina_plugin) | JavaScript | IINA plugin for fetching subtitles from SubtitleCat |

## Terminal & CLI

| Project | Stack | Description |
|---------|-------|-------------|
| [textual-tetris](https://github.com/dev-ansung/textual-tetris) | Python, Textual | Full Tetris clone in the terminal with ghost piece, scoring, and speed-level progression; runs via `uvx` |
| [terminal-svg-drawing](https://github.com/dev-ansung/terminal-svg-drawing) | Python | Modular terminal drawing app with SVG import/export; renders shapes interactively in the terminal |
| [discord-music](https://github.com/dev-ansung/discord-music) | Python | Full-duplex audio between Discord voice gateway and VLC using Named Pipes to bridge the audio stream |

## Data & Scraping

| Project | Stack | Description |
|---------|-------|-------------|
| [youtube_scrapper](https://github.com/dev-ansung/youtube_scrapper) | Python | YouTube metadata scraper |
| [llm-youtube-transcript](https://github.com/dev-ansung/llm-youtube-transcript) | Python | Feeds YouTube transcripts to LLMs for summarization and Q&A |
| [Company-Location-Fetcher](https://github.com/dev-ansung/Company-Location-Fetcher) | Python | Uses Gemini AI to enrich company location data from Excel spreadsheets |
