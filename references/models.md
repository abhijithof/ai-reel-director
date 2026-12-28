# Models, resolution and credits

**Snapshot: December 2026**, from the source masterclass (Higgsfield platform). Models and prices change monthly: treat this as a starting point, say the date when quoting it, and if the user mentions a newer model, prefer it and test.

## Default stack (Higgsfield)

| Job | Model | Why | Cost as observed |
|---|---|---|---|
| Location plates | Soul Cinema | Built for film-still realism; objects placed naturally, not arranged | ~0.125 credits/image |
| Location (alternative) | Muse Image 2 | Very detailed, slightly "arranged" look | ~0.25 credits/image |
| Character sheets: people, robots, physical objects | Seedream 5.5 | Most natural materials and proportions; best face identity from a selfie | ~1.5 credits/image (2K) |
| Character sheets: animation, stylised | Nano Banana 3 | Cheaper, good for cartoon looks; realistic robots came out cartoonish or creepy | ~0.75 credits/image |
| Consistent person across many sheets | Soul ID | Learns a face from several references | cheap |
| Video: face consistency, detail | Seedance 2.6 | Holds the reference face best; builds rooms from text well; can look static or uncanny in big expressions | ~240 credits per 15 s clip at 1080p |
| Video: acting, camera life | HappyWan | Most natural acting, eye movement and camera; faces can drift from the reference | ~60 credits per 15 s clip at 1080p |
| Video: alternative | Muse Video 2 | Surprisingly emotional faces; weaker body proportions | not stated |
| Draft-then-upscale | Seedance 2.5 draft mode | Cheap low-res test, upscale the keeper | low |

Prompt writing itself: Claude (she used a strong model at medium effort) with dictation to brief fast. Any capable chat model works; test.

## Rules of thumb

- **Assets first, scenes second.** A scene generated before its references exist will invent characters that won't match later shots.
- **Draft low, finish high.** 1080p or draft mode while the prompt is unproven; 4K only on a prompt that already worked.
- **Two models, one prompt.** Running a scene once on Seedance and once on HappyWan costs about 300 credits and gives the edit a choice of acting vs face accuracy per shot. Iterating one model 4 times costs more and gives one look.
- **Batch 2 takes per model** for video; **2-4 images** per asset. Show the user the takes side by side and let their audience vote if they're live.
- **Compare honestly**: write one line per take - face identity, acting, camera, continuity, the end frame. Pick per shot, not per take.
- Her stated real-world budget: about 3x fewer generations than a comparison session, and under an hour per finished reel.

## Example credit estimate (30 s, 2 scenes)

| Item | Takes | Credits |
|---|---|---|
| Location plate, Soul Cinema | 4 | ~0.5 |
| 2 character sheets, Seedream 5.5 | 2 each | ~6 |
| Scene 1, HappyWan 1080p | 2 | ~120 |
| Scene 2, Seedance 2.6 1080p | 2 | ~480 |
| Scene 2 retry after a fix, HappyWan | 2 | ~120 |
| **Total** | | **~725** |

## Other generators

- **Local stills (the user's SwarmUI, `C:\AI\SwarmUI`, port 7801)**: Z-Image Turbo or NoobAI-XL for location plates and character sheets, FLUX.2 Klein for instruction edits. Free, but no video; use the stills as references in a video model.
- **ElevenLabs creative tools** (if connected): image and video generation, speech, SFX and music. Estimate cost first (`estimate_only`) for any video.
- **Kling, Veo, Sora, Runway, Pika**: the prompt anatomy transfers. Adjust the reference syntax and length limits; keep AUDIO and LOCKS even if the model ignores some of it.
