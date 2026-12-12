# 2D flat cartoon videos for free (character sheets + rigs)

Make unlimited 2D flat cartoon episodes in a simple preschool style without any AI video model. Build each character once (a character sheet, then a code rig), and every new episode is just a new story.

Free tools used: Claude (free) for the script, Google Flow for the character sheets, OpenCode (with a free model such as DeepSeek) for the rigs and animation, and Kokoro for the voices.

## Prompt 1: the character sheet (Google Flow)

Run once per character. Keep the best result and save it as an image.

```text
Create a character reference sheet for a 2D flat cartoon character in a simple preschool animation style: thick clean outlines, flat solid colours, no gradients, no shading, no texture, rounded simple shapes, plain white background.

Character: [describe the character, e.g. a small pink pig girl wearing a red dress].

Show the character in front view, side view (facing right), back view and three-quarter view, all at the same scale, standing in a neutral pose with arms slightly away from the body.

Below the turnaround, show: 6 mouth shapes for lip-sync (closed, A/I, E, O, U, M/B/P), 3 eye states (open, half-closed, closed) and 4 hand poses (open, pointing, waving, fist).

Keep proportions and colours exactly identical across every view. 16:9, high resolution, no text labels.
```

## Prompt 2: the character rig (OpenCode or Claude Code)

Open OpenCode (or Claude Code) in your project folder, put the sheet image there, and send:

```text
I have a character sheet image for my cartoon character [name] at [file path]. Build a reusable animated rig for this character in code (HTML/SVG + JavaScript, or Remotion).

- Split the character into separate layers: head, body, upper arms, lower arms, hands, legs, eyes, mouth.
- Set pivot points at the neck, shoulders, elbows, hips and knees so every part rotates naturally.
- Add reusable animations: idle breathing, blinking, walking, waving, pointing, head turn, and talking (swap the mouth shapes from the sheet in sync with the audio).
- Keep the flat 2D style exactly as it is on the sheet.
- Save everything in a /characters/[name] folder with a short README, so I can reuse this character in any new episode just by calling these animations.
```

## Every new episode

Once the whole cast is rigged, write a new story and ask OpenCode to make the episode with the same characters. For the voices, install Kokoro (free, runs on your computer, 50+ voices) and give each character its own voice.
