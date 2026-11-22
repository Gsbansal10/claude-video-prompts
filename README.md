# Claude video prompts

Copy-paste prompts that make complete animated videos with a coding agent such as Claude Code.

## Prompts

| Prompt | What it makes |
|---|---|
| [Cute animal cartoon](cute-animal-cartoon/) | A bright, flat, preschool-TV-style story with original animal characters, voices and sound effects |

## How to use

1. Make a new, empty folder and open Claude Code (or another coding agent) in it.
2. Put your audio service's API key in a `.env` file in that folder (for example `ELEVENLABS_API_KEY=...`).
3. Copy the prompt, fill in the few settings at the top (or leave them blank), and paste it.
4. The agent shows you the script and a few still frames before the full render. Answer briefly and let it continue.

You need Node.js and ffmpeg installed. Voices and sound effects use your own audio service credits.
