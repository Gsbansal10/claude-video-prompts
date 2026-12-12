# A month of faceless YouTube videos in one day

Five prompts that take a faceless channel from titles to finished videos in one Claude Desktop chat: 10 titles, 10 scripts, ElevenLabs voiceovers, one Nano Banana image per sentence, and the final videos put together with Whisper and FFmpeg. No video editor needed.

## Before you start

- Claude Desktop (or Claude Code) with access to a folder on your computer.
- Python 3 installed.
- API keys saved on your computer as environment variables:
  - `ELEVENLABS_API_KEY` for the voiceovers (prompt 3)
  - `GEMINI_API_KEY` for the images (prompt 4)

Send all five prompts in the same chat, one after the other, waiting for each step to finish.

## Prompt 1: 10 title ideas

Open the channel you want to learn from, go to its **Popular** tab and take a screenshot of its videos. Paste the screenshot into Claude, then send:

```text
Give me 10 more title ideas like these, in the same niche, which have good viral potential.
```

## Prompt 2: the scripts

```text
Now I want you to write a full YouTube narration script for each of these 10 titles. Match the tone and style of the channel in the screenshot.
- Each script should be about 1,500 words (roughly 10 minutes of narration).
- Open with a strong hook in the first 15 seconds.
- Write pure narration only: no headings, scene directions, or speaker labels.
- Create a folder called youtube-videos. Inside it, make one folder per video, named after its title in lowercase with hyphens (e.g. why-ancient-rome-collapsed).
- Save each script as script.txt inside its video's folder.
```

## Prompt 3: the voiceovers (ElevenLabs)

```text
Write and run a Python script that generates a voiceover for every script.txt inside the youtube-videos folder, using the ElevenLabs API.
- Read the API key from the ELEVENLABS_API_KEY environment variable.
- Use the voice named "Todd". Look up its voice ID through the ElevenLabs voices API.
- Use the ElevenLabs v4 Turbo model.
- ElevenLabs has a per-request character limit, so split each script into chunks at sentence boundaries, generate each chunk, and join them into one file.
- Save it as voiceover.mp3 in the same video folder as its script.txt.
- Skip any video folder that already has a voiceover.mp3, so I can rerun it if it fails midway.
```

Swap "Todd" for any voice in your ElevenLabs library.

## Prompt 4: the images (Nano Banana)

```text
Write and run a Python script that generates one image per sentence for every script.txt inside the youtube-videos folder. For each video folder:
1. Split script.txt into sentences.
2. For each sentence, use Gemini to write a detailed image-generation prompt that visually represents it. Keep one consistent art style across the whole video: cinematic, realistic, dramatic lighting.
3. Generate each image with the Nano Banana 2.1 model in 16:9.
4. Save the images in an images folder inside the video folder, as 1.jpg, 2.jpg, 3.jpg… in sentence order.
5. Save each sentence with its image prompt to image-prompts.csv in the video folder.
Read the API key from GEMINI_API_KEY. Retry failed calls, and skip images that already exist.
```

Change the art style in step 2 to match the channel you are making.

## Prompt 5: the final videos (Whisper + FFmpeg)

```text
Write and run a Python script that builds the final video for every folder inside youtube-videos. Install OpenAI Whisper and FFmpeg if they're missing. For each video folder:
1. Transcribe voiceover.mp3 with Whisper (locally) using word-level timestamps.
2. Align those timestamps to the sentences in script.txt, split the same way as in the image step, so each sentence gets a start and end time.
3. Show each image from the images folder (1.jpg, 2.jpg…) for exactly as long as its sentence is spoken. Add a slow zoom (Ken Burns effect) so the images don't look static.
4. Combine everything with voiceover.mp3 using FFmpeg into a 1920x1080, 30fps video.
5. Save it as final-video.mp4 in the same video folder.
```

In 20 to 30 minutes every video is ready:

```text
youtube-videos/
  why-ancient-rome-collapsed/
    script.txt
    voiceover.mp3
    image-prompts.csv
    images/1.jpg, 2.jpg, ...
    final-video.mp4
```

## Want help setting this up?

Book a free 30-minute call through the link in my Instagram bio.
