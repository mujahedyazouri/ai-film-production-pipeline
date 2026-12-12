# AI Film Production Pipeline

`🟢 In production — used on my own channels`

The process behind THE AWAKENING and THE PATTERN on Inward Shift: real storytelling first, then AI generation with consistent characters, then professional finishing.

## The problem

Most AI videos look random: the character changes face every shot, there is no story, the audio is too loud or too quiet. Good AI film needs a production pipeline, not just a prompt.

## What it does

- Script and beat sheet before any generation
- Shot list with camera, lighting and emotion per shot
- Character consistency across scenes
- Generation with Kling / Higgsfield, with review and re-takes
- Finishing: edit, captions (incl. Arabic), music ducking, -14 LUFS delivery
- Cut-downs into vertical reels for every platform

## How it works

![Architecture](architecture.svg)

1. The story is written first, with every spoken line timed.
2. Each shot gets camera, light and emotion notes; characters get a reference sheet.
3. Keyframe images lock the look of each shot.
4. Video models animate the keyframes.
5. Every clip is reviewed; weak ones are regenerated.
6. Clips are joined, captioned, mixed and mastered to platform loudness.
7. The film is delivered plus short vertical cut-downs.

## Stack

`Kling` · `Higgsfield` · `Python` · `ffmpeg` · `n8n`

## Results

- THE AWAKENING: https://youtu.be/21ZOm7zjQYs
- THE PATTERN: https://youtu.be/XtDMEVoL9i0
- Channel: https://www.youtube.com/@INWARD_SHIFT

## Good fit for

- Brands that want a cinematic ad or story
- Creators who want a film, not a slideshow


---

## Want this for your business?

I build this kind of system end to end: design, build, testing, handover and support. Every build is customised to your tools, your language (Arabic / English) and your process.

| | |
|---|---|
| 🌐 Website & AI assistant | [mujahedyazouri.com](https://mujahedyazouri.com) |
| 🟢 Fiverr | [fiverr.com/mujahedyazouri](https://www.fiverr.com/mujahedyazouri) |
| 🟩 Upwork | [Hire me on Upwork](https://www.upwork.com/freelancers/~01900f72b7b37ce03d) |
| 🟠 خمسات | [khamsat.com/user/mujahedyazouri](https://khamsat.com/user/mujahedyazouri) |
| 🔵 مستقل | [mostaql.com/u/mujahedyazouri](https://mostaql.com/u/mujahedyazouri) |
| 💼 LinkedIn | [in/mujahed-yazouri](https://www.linkedin.com/in/mujahed-yazouri) |
| ✉️ Email | contact@mujahedyazouri.com |

> This repository is a **showcase**. The production workflows, prompts, credentials handling and client-specific logic are not published.
