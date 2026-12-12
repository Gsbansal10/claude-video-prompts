# Make YouTube videos in batches with Claude

The way to do YouTube next to a full-time job: don't make videos one by one. Plan a whole month at once, then do each step for all the videos together.

## Prompt 1: a batch of video ideas (Claude)

```text
My YouTube niche is [niche] and my audience is [who they are]. Give me 10 video ideas for my next batch. For each one, give a title under 60 characters, the core hook in one line, and why this audience would click. Make the 10 ideas genuinely different from each other: mix formats (explainer, story, list, myth-busting, comparison) and don't use the same title template twice.
```

Then ask Claude for the scripts of all 10 in the same chat, edit them, and save each as a .txt file in a `scripts` folder.

## Prompt 2: all the voiceovers at once (Claude Code)

```text
Write a Python script that generates voiceovers in bulk with the ElevenLabs API. It should read every .txt file in a /scripts folder, send each one to ElevenLabs with voice ID [voice_id] and model [model], and save the audio as an .mp3 with the same file name in an /audio folder. Skip files that already have audio, retry failed requests up to 3 times, and read the API key from an environment variable called ELEVENLABS_API_KEY. Include setup steps.
```

Recording your own voice instead? Block 3 hours on a weekend and record every video's voiceover in one sitting.

## Visuals and editing

A timeline editor (CapCut, Filmora, Premiere Pro) makes batching impossible. Do the visuals and editing with an AI agent (Claude Code, Antigravity or OpenCode) and turn your editing style into a reusable workflow, so the same style applies to every video in the batch.
