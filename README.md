# Claude video prompts

Copy-paste prompts that make complete videos with Claude (Claude Desktop or Claude Code).

## Prompts

| Prompt | What it makes |
|---|---|
| [Cute animal cartoon](cute-animal-cartoon/) | A bright, flat, preschool-TV-style story with original animal characters, voices and sound effects |
| [Faceless channel in one day](faceless-channel-in-one-day/) | 10 faceless YouTube videos in one Claude chat: titles, scripts, ElevenLabs voiceovers, Nano Banana images, final videos with Whisper + FFmpeg |
| [2D cartoon character sheets](2d-cartoon-character-sheets/) | Free 2D flat cartoon episodes: character sheets in Google Flow, reusable rigs in OpenCode, voices with Kokoro |
| [Free stock footage](free-stock-footage/) | A Claude Code prompt that finds and trims stock clips per scene, plus a list of free stock, archive and museum sources |
| [Batch YouTube videos](batch-youtube-videos/) | Plan 10 videos at once and generate all their voiceovers in one go with ElevenLabs |

## How to use

Each prompt's folder has its own steps. For the cartoon prompt:


1. Make a new, empty folder and open Claude Code (or another coding agent) in it.
2. Put your audio service's API key in a `.env` file in that folder (for example `ELEVENLABS_API_KEY=...`).
3. Copy the prompt, fill in the few settings at the top (or leave them blank), and paste it.
4. The agent shows you the script and a few still frames before the full render. Answer briefly and let it continue.

You need Node.js and ffmpeg installed. Voices and sound effects use your own audio service credits.
