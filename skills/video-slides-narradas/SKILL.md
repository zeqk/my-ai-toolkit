---
name: video-slides-narradas
description: Turn an idea or written draft into an MP4 video with animated slides, synchronized text-to-speech narration, and user-provided screenshots or images as visual references or assets.
---

# Narrated slide video

Turn an idea, written draft, or reference material into a video composed of slides or scenes with narration generated from text. Generate narration with text-to-speech (TTS); do not use user-recorded audio as narration. Synchronize the audio, scene durations, and visual elements.

## Inputs

Use whatever the user provides:

- Idea, draft, article, or key points.
- Screenshots and images to use as references or include in the video.
- Language, tone, audience, approximate duration, and format, if specified.

Ask focused questions about the goal, audience, and other relevant details not already provided, and request screenshots or images to use as references or assets. Do not ask for screenshots again if the user has already supplied appropriate ones. If the user declines or leaves nonessential preferences unspecified, choose reasonable defaults and state them briefly. Use 16:9 landscape at 1920x1080 and 30 fps by default, unless the user requests another format or the intended platform clearly calls for one.

Treat provided images as design references or visual assets according to context. Do not alter them in ways that change their meaning. Preserve known attribution and usage restrictions.

## Workflow

1. **Research the subject.** Search the internet for current, relevant official sources and use them together with the user's answers and materials to develop the content. Verify factual claims against those sources and record their URLs. If official sources or internet access are unavailable, explain the limitation and ask the user how to proceed; do not present unverified claims as researched facts.
2. **Structure the content.** Summarize the goal and create a scene-by-scene script. For each scene, define narration, concise on-screen text, visual intent, and transition. Keep narration natural; do not put the entire script on the slide.
3. **Plan timing.** Estimate scene durations from the narration. Use the actual generated TTS audio duration as the source of truth, adding short pauses or visual holds where useful. Do not speed up speech to make it fit; revise the script or composition if a scene runs too long.
4. **Prepare visuals.** Use the user's images where appropriate. Create graphics, backgrounds, shapes, text, and animations in code. If an image fills a scene, crop it without stretching or hiding important information.
5. **Generate narration.** Use **Kokoro-82M locally** as the default TTS engine. Generate a separate audio file for each scene from that scene's narration, following the requested language, pronunciation, tone, and voice as supported by Kokoro. Select an available voice that matches the requested language; do not invent voice identifiers. The model/runtime may need to be installed and model weights downloaded before first use. Do not send narration text to a cloud TTS service or silently switch providers. If Kokoro cannot run or does not support a required language or voice, explain the blocker and ask before choosing an alternative. Do not silently omit narration or produce a silent MP4 as the final deliverable.
6. **Synchronize audio and visuals.** Assign each generated audio file to its scene. Align text, images, and animations with narration. If the provider returns word- or phrase-level timestamps, use them to synchronize captions and emphasis; otherwise synchronize at scene level and use the actual audio to place pauses.
7. **Render and verify.** Render the final deliverable as an MP4 containing both video and generated narration. Use H.264 video and AAC audio unless the user or target platform requires another compatible encoding. Ensure speech is intelligible, levels are consistent, and audio does not cut off abruptly. Include captions when useful or requested. Verify scene durations, image placement, audio/video synchronization, and clean endings.

## Default implementation

Prefer **Remotion with React and TypeScript** to compose animated scenes and render the MP4. Use **Kokoro-82M** through a local TTS runtime for narration, and **FFmpeg** when needed to mix tracks, normalize levels, or convert formats. Keep TTS behind a small function or interface so the implementation remains maintainable, but do not replace Kokoro with a cloud provider without the user's approval.

When using Python for narration or other project code, manage its dependencies with **uv**. Reuse an existing Python project when appropriate; otherwise initialize one with `uv init` in the video project directory. Declare dependencies with `uv add`, install them with `uv sync`, and run project scripts with `uv run`. Use `uvx` for standalone tools that should run in temporary environments, not to install the project's dependencies. Include the commands needed to reproduce the environment.

When working in a Git repository, add or update appropriate `.gitignore` rules for generated content, including `node_modules/`, render output directories, Python virtual environments and caches, generated narration, and generated timing files. Preserve existing repository conventions and keep source files, dependency manifests, and lockfiles tracked. Do not ignore a deliverable the user explicitly wants committed.

Adapt the implementation if the project already uses another suitable technology. Do not add unnecessary dependencies or external services. Do not invent an endpoint, voice, API key, or synchronization capability that the provider does not document.

## Suggested project structure

- `src/Video.tsx`: composition and scenes.
- `src/scenes/`: per-scene components.
- `src/storyboard.ts`: narration, on-screen text, and scene metadata.
- `public/assets/`: provided images or generated visual assets.
- `public/audio/`: generated Kokoro narration, never credentials.
- `scripts/generate-voice.ts`: script-to-audio generation using the selected local Kokoro runtime.

Adapt these paths to the repository's conventions. Do not duplicate the script between TTS generation and composition; both should use the same source of data.

## Deliverables

- Provide the video source code and exact commands to regenerate the narration and render the video.
- Include the URLs of the official sources used to develop the content.
- The required final output is an `.mp4` file with Kokoro-generated narration synchronized to its scenes. If the environment supports the workflow, render and deliver this file, then verify playback and synchronization.
- If Kokoro or rendering cannot run in the current environment, state exactly which runtime, model, or tool is missing. Do not switch to a cloud provider without approval or present an incomplete project as the finished video.
- Never claim the video was rendered or synchronized unless the final MP4 was verified.
