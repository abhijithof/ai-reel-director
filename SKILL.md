---
name: ai-reel-director
description: Direct a scroll-stopping AI video reel or AI short film from idea to post, the way top AI creators do it - an identity line, a proven viral mechanic, one-line concepts, a director's brief, copy-paste prompts for character sheets, location plates and multi-shot video scenes (Seedance, HappyWan, Kling, Veo, Sora, Muse, Soul Cinema, Seedream, Nano Banana or any generator), a generation and credit plan, a fix list for bad takes, an edit plan with match cuts, and a batch-of-10 posting and review loop. Use this whenever the user wants to make a viral AI video, AI reel, AI short film, cinematic AI clip, "dreamcore" or portal-style video, wants to put themselves (from a selfie) into an AI scene, wants character sheets or video prompts, asks for Higgsfield or Seedance prompts, wants to recreate or riff on a viral AI trend, wants AI video ideas for a brand, page or podcast, or says their AI videos look fake, floaty, "AI slop" or get no views - even if they never say "skill" or "prompt".
---

# AI Reel Director

Everyone has the same AI video models now, so the tools are not the edge. What makes an AI reel travel is (1) a **mechanic** the viewer's brain can't ignore, (2) a **real person and a real memory** inside it, and (3) prompts written like a director's shot list, not like a wish. This skill turns an idea into a **Reel Pack**: concept, brief, copy-paste prompts, generation plan, edit plan and a posting loop.

Be honest with the user about one thing up front, once: no process guarantees a viral video. Even the creator this method comes from had reels at 28M, 400K and 63K views with the same method. The method raises the odds and the speed; volume does the rest.

The method is distilled from a 4-hour masterclass by the AI creator kaye.creatives (1.1M followers in about 6 months) and her published prompts; see `references/source-notes.md`. Teach the method, never pass her work off as the user's, and don't copy her prompts word for word into a pack: write fresh prompts with the same structure.

## Where things live

- Reel Packs go in `C:\Users\USER\reel-lab\<yyyy-mm-dd>-<slug>\`.
- The user's creator profile (identity line, formats that worked, stats) lives in `C:\Users\USER\reel-lab\profile.md`. Read it first if it exists; create it when the identity line is settled. It is what lets the skill learn from the user's own results over time.

## Reference files (read when you reach that stage)

| File | Read it when |
|---|---|
| `references/mechanics.md` | choosing or explaining the mechanic, or breaking down a reference reel |
| `references/prompt-anatomy.md` | writing any image or video prompt (templates + camera, lens, light and sound vocabulary) |
| `references/models.md` | picking models, resolution, batch counts and a credit budget |
| `references/fix-and-edit.md` | a take came out wrong, or planning the edit, match cuts and sound |
| `references/growth-loop.md` | the identity line, the batch of 10, posting and reviewing results |

## Modes

Pick the mode from the request; most requests are mode A.

- **A. Full Reel Pack** - "make me a viral AI reel about X". Run stages 1-8.
- **B. Break down a reference** - "why did this go viral / make my version of this". Stage 2 on the reference, then offer mode A with 3 versions for the user's niche.
- **C. Prompts only** - the concept is already decided. Stages 4-6.
- **D. Fix a take** - "my robot looks creepy / face morphs / camera floats". Go straight to `references/fix-and-edit.md`, diagnose, rewrite the prompt, and say which takes can be saved in the edit instead of regenerated.
- **E. Batch and review** - "plan my next 10 reels" or "here are my stats". `references/growth-loop.md`.

## The workflow (mode A)

### 1. Intake (one message, only what's missing)

Get these, defaulting where you can and saying the default:

- **Who is it for**: the user's own page, a brand or client, a podcast or event. A brand still needs a human memory inside it (see stage 2).
- **Identity line** from `profile.md`. If none exists, help write one now: "I am ___ for ___, known for ___", rooted in what they loved or dreamed about as a kid (`references/growth-loop.md`). Every idea gets tested against it, which is what stops a page from looking like a random drawer of videos.
- **The person on screen**: the user's own selfie, a consenting person, an original character, or faceless (hands, back, voice). Only put a real person's face in a scene with their consent.
- **Generator**: default to the Higgsfield stack in `references/models.md`; adapt if the user names another tool.
- **Format**: default 4:3 for cinematic story pieces (intimate, filmic, still works in a vertical feed), 9:16 for trend-native or talking content. Length default 15-30 s.

Starred questions with an example answer under each beat open questions. If the user says "just go", use defaults.

### 2. Concept: mechanic + memory

Read `references/mechanics.md`. Then write **3 concepts**, each as:

```
★ <title> — <logline in one sentence>
  Mechanic: <the one-line rule the brain reacts to>
  Memory/dream: <the human thing hidden inside>
  Hook (0-2 s): <what's on screen in the first frame>
  Payoff: <the moment people share it for>
  Fits identity because: <one line>
```

Recommend one. The formula behind her three biggest reels, and the test for every concept: **something the viewer already knows + a real person in it + a childhood dream or memory hidden inside**. A brand version swaps the dream for the owner's or customer's memory (a kid saving coins all week for one burger, who grows up and gives a kid a free one).

Copy the mechanic, never the video: if someone else's reel already went viral, the same video with a new face is a repeated joke. Keep the reason it worked and build a new surface on it.

If the user wants a deeper creative concept stage, `edit-concept` covers it; this stage is the short version tuned for AI reels.

### 3. Director's brief (before any prompt)

Write a short brief and get a yes before writing prompts, because every prompt inherits it and a wrong brief wastes credits on every take:

- **Story beats** with seconds (e.g. 0-12 s museum, 12-27 s memories, 27-30 s return).
- **Cast**: every character, with age, height and one defining look detail.
- **Locations**: as few as possible. One real location plate is often enough; secondary rooms can be described in text inside the scene prompt.
- **Look**: aspect, camera body and lens, handheld or locked, light, film stock feel.
- **Sound**: music chosen *before* making the video (she builds the visual to the track), or "SFX only, no music" for realism; note where music is diegetic.
- **The cut**: where the hard cuts and the match cut fall, and what the last frame of each scene is, because the last frame is what the next scene cuts from.

### 4. Asset prompts

Read `references/prompt-anatomy.md` and write one prompt per asset, assets before scenes, so the scenes know exactly what everything looks like:

- **Character sheets**: a 3-panel triptych on a plain studio background (front portrait, full body with a scale mark, 90° profile), exact height and age, the outfit "in every panel", and a "LOOK" block that frames it as a real photographed object or person.
- **Age variants** of the same person (6-year-old, 21-year-old) from one selfie, with an explicit list of features to keep and features to change.
- **Location plate**: camera height, real dimensions in metres, every hero object placed by screen position, any signage text, light, style.

Reuse beats regeneration: check `profile.md` and earlier packs for character sheets that already exist.

### 5. Scene prompts

One video prompt per scene, built from labelled blocks: FORMAT, CAST, LOCATION, SHOT 1..n with timecodes, ACTING, CAMERA, LENS, LIGHT, AUDIO, STYLE, LOCKS. The two blocks most people skip carry the most weight:

- **AUDIO** lists exactly what is heard and says "exactly this and only this", or the model adds generic music.
- **LOCKS** pins counts and continuity (how many people, where the hero object stands, what the last frame is), because video models drift on exactly those things.

For a reveal, keep the payoff **out of frame** until a motivated camera move shows it, and keep look direction = movement direction = reveal direction (the Castle reel works because she looks left, runs left, and the phone lifts to reveal the palace on the left).

### 6. Generation plan

From `references/models.md`: which model per asset and scene, resolution (draft 1080p or lower, 4K only once the prompt works), how many takes per model, and an estimated credit total. Running the same scene prompt on 2 models usually costs less than iterating one model 4 times, and gives the edit more to choose from.

### 7. Review the takes, then fix in words

When the user brings takes back (or describes them), judge each against the brief: face identity, acting, camera feel, continuity, the end frame. Then either:

- **save it in the edit**: take each shot from whichever model did it best (acting from one, face consistency from another), or
- **rewrite the prompt**: name what went wrong and the change, as a short numbered list, then the new full prompt. See `references/fix-and-edit.md` for the common failures and their fixes.

### 8. Edit plan and posting

- Shot-by-shot assembly with in/out seconds and the source take for each shot.
- The match cut: reuse the end frame of scene 1 as the return at the end if a clean match didn't generate.
- Music and SFX: hand off to `cinematic-score-design`, `sound-effects` or `openverse-sfx` if the user wants it built; export with `reel-export`.
- Caption and first-frame text (short, curiosity, no spoilers of the payoff).
- Add the reel to the batch tracker (`assets/batch-tracker.csv` copied into the pack) and remind the user that this is 1 of 10, not the one.

## The Reel Pack (output)

Write these files into the pack folder, then summarise in chat in a few lines with the folder path:

```
<pack>/
  pack.md            concept, brief, shot list, generation plan, edit plan
  prompts/
    01-<asset>.txt   one copy-paste prompt per file, in the order to run them
    ...
    10-scene-1.txt
    11-scene-2.txt
  tracker.csv        this reel's row in the batch tracker
```

Prompts go in separate `.txt` files because the user copies them straight into a generator; anything else (tips, model notes) stays in `pack.md` so it never pollutes a prompt.

`pack.md` structure:

```
# <Title>
Logline · Identity line · Format (aspect, length) · Mechanic

## Concept          (the chosen one + 2 runners-up in one line each)
## Brief            (beats with seconds, cast, locations, look, sound, cut plan)
## Prompts          (table: file · what it makes · model · inputs to attach/tag)
## Generation plan  (model, resolution, takes, est. credits)
## Edit plan        (shot · source take · in-out · note; match cut; music)
## Post             (caption, first-frame text, posting note, next 2 episode ideas)
```

## Quality bar before you hand over

Reread the pack as the person who has to paste it into a generator at 1 a.m.:

- Every character and location in a scene prompt is either attached as a reference (and the prompt says which tag) or fully described.
- Every scene has timecodes adding up to its length, an AUDIO block and a LOCKS block.
- The first 2 seconds of the reel show something that makes a stranger stop.
- The concept passes the identity line and the formula (known thing + real person + hidden memory).
- Nothing in a prompt is a vague adjective that a camera can't see ("epic", "beautiful", "amazing"); replace with what is physically in frame.
