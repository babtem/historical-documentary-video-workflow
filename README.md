# Historical Documentary Video Workflow

Create a documentary explaining the history of a subject and how it was built. Use realistic historical scenes from AI-generated images and free stock images. Do not include a presenter introduction.

## Requirements

- A browser-capable agent that follows `SYSTEM_PROMPT.md`.
- VideoExpress generation access.
- Narration from VideoExpress voice or Google AI voice. Do not use CloneVoice.
- Stock images licensed for the intended use; record source URLs and attribution requirements.

This repository contains browser automation instructions. It is not a standalone executable or direct API workflow.

## How to use

1. Load `SYSTEM_PROMPT.md` as instructions for your browser automation agent.
2. Provide the topic or script, aspect ratio, duration, and voice preference.
3. The agent researches the topic, writes narration, gathers realistic visuals, creates narration, and assembles the timeline in VideoExpress.
4. Save the project and select Export Video. Do not download or publish the video.

| Input | Default |
|---|---|
| Idea/Script | Supply a historical topic or your own script |
| Aspect ratio | Landscape 16:9; vertical 9:16 is supported |
| Duration | 60 seconds, up to 5 minutes |
| Narration voice | VideoExpress voice; Google AI voice as an alternative |

Example: `Topic: Explain the history of medieval London Bridge and how it was built. Ratio: Landscape. Duration: 120 seconds. Voice: VideoExpress.`

## Visual approach

Use photorealistic, historically grounded scenes. Combine generated images with free stock images that fit the period, location, materials, tools, clothing, and architecture. Use stock images only when their license allows the intended use and keep a source and attribution list. Do not use watercolor or illustration styles. Use image-to-video or camera motion where appropriate. Keep scenes varied and connected to the narration.

## Narration and timing

Create one complete narration track using VideoExpress text-to-speech or Google AI voice. Never use CloneVoice. Reuse the finished narration unchanged; do not regenerate, cut, trim silence, or change playback speed to force a target runtime. Align visuals to the narration and extend video coverage to the audio clip's right edge. Trim only excess video after narration ends.

## Editing preferences

- No presenter intro, presenter character, talking-head shot, or avatar segment. Begin with a compelling historical visual and narration.
- Keep generated and stock imagery realistic and period appropriate.
- Mute documentary source audio beneath narration when needed.
- Do not add subtitles or visible shot labels unless requested.
- Reuse completed assets when resuming production.
- Do not use routine playback QA or unrequested Share actions.
- Save the project and stop after selecting Export Video; do not download or publish it.

Review generated visuals, factual accuracy, and stock-image licensing before publishing.
