# Prompt anatomy

Prompts that work read like a production document: labelled blocks, physical facts (metres, seconds, millimetres, screen positions), and explicit locks. Models drift wherever the prompt is vague, so the craft is deciding what to pin down.

General rules:

- **Physical, not poetic.** "9 m white walls, a grid of frosted ceiling panels" beats "a breathtaking gallery". If a camera can't see it, cut it.
- **Numbers anchor scale and timing.** Heights, ages, distances from lens, camera height, seconds per shot.
- **Name positions on screen.** LEFT MIDGROUND, RIGHT FOREGROUND, "in the right third of frame".
- **Say what each reference is for.** "@selfie: face only - ignore clothes, hair styling, pose, light."
- **Caps for the blocks and the few non-negotiables**, not for everything. When everything shouts, nothing does.
- **Write in the language of the shoot**: operator, lens, shoulder rig, shutter. Models trained on film stills and behind-the-scenes text respond to it.
- **Don't fill every gap.** Over-specifying minor props can make a model stiff; letting it add small details sometimes gives the best take. Pin what the story depends on, leave set dressing loose.

Placeholders below are in `<angle brackets>`. Tag names (`@selfie`, `@character_sheet`, `<<<image_1>>>`) depend on the generator: use whatever its reference syntax is and tell the user which file to attach to which tag.

---

## 1. Location plate (still image)

```
<One sentence: what the place is>, photographed from about <1.4> metres above the ground, standing <where>, looking <direction> toward <what>.

THE SPACE: <size in metres>, <walls/sky/ceiling materials and colours>, <one scale cue - a small door, a person-sized object - that proves how big it is>.

THE GROUND: <surface, texture, paths>.

THE HERO OBJECTS, exactly these, spaced <far apart / clustered>:
- <SCREEN POSITION>: <object, size, material>
- <SCREEN POSITION>: <object>
- <SCREEN POSITION>, the hero: <the one object the story turns on, described precisely>

<Any signage: the exact words, font feel, where>.

<Atmosphere: empty/busy, sound-feel, still air>.

LIGHT: <source, direction, quality, how it falls on each surface>.

STYLE: realistic cinematic film still, <aspect>, <lens look e.g. spherical 35 mm>, fine film grain, <palette in 3-5 named colours>.
```

Make **one** plate per film where possible. Secondary places can be written as a `LOCATIONS:` block inside the scene prompt; current video models build convincing rooms from text alone.

Twist the reference: if the obvious version of a place is dark and creepy, try bright and calm. Contrast with the story's emotion hits harder (a clean, peaceful museum makes the sad line sadder).

---

## 2. Character sheet - object, creature or robot

```
Character reference sheet, a triptych of three panels side by side on a seamless pure white studio background, the same <character> and the same lighting in all three panels.

LEFT PANEL: close-up front portrait of the head, eyes to camera.
MIDDLE PANEL: full body head to toe, neutral relaxed pose, filling the panel height, the whole outfit visible; a thin horizontal scale line with a small "<2 m>" mark at the top of the head - the only marking on the sheet.
RIGHT PANEL: close-up side profile of the head at exactly 90 degrees, showing <the detail that defines the side view>.

THE <CHARACTER>: <height>, <body proportions in plain terms - e.g. legs more than half the body height>, <posture and temperament as body language>.
HEAD: <shape, material, colour>; <eyes - what makes them read as alive>; <mouth>; <one small identifying mark>.
<OTHER PARTS>: <neck, hands, joints - materials>.
CONDITION: <brand new / worn / patched> - <materials named>.

WEARING IN EVERY PANEL - in the portrait, the full body and the profile: <each garment with fabric, colour, fit, length>, real fabric with natural folds.

LOOK: a practical-effects prop <or: a real person> photographed on set as a real physical object - photorealistic, true-to-life <materials>. Soft even studio light with a subtle shadow, shot on ARRI Alexa 35, <aspect>.
```

Why each piece: three views give the video model every angle; the scale mark fixes size relations between characters (a child must read as a child next to an adult); "wearing in every panel" stops outfits vanishing in the profile; "practical-effects prop" pulls the look away from CGI.

A related character (child of the adult robot, sibling, pet) says "from the same family and the same design as <the first>", then only the differences. Attach the first sheet as a mood reference.

Faces: friendly characters need rounded features and soft eyes; square mouths and hard visors read as creepy. If a sheet comes out with two different-looking faces, mask the off one before using it as a reference, or the video model won't know which to follow.

---

## 3. Character sheet - a real person from a selfie

```
Photorealistic character reference sheet of the person in @selfie, a triptych of three panels on a seamless light grey studio background. The same person, the same outfit and the same lighting in all three panels.

LEFT PANEL: close-up front portrait, eyes to camera, calm neutral expression.
MIDDLE PANEL: full-body front view, relaxed, arms at the sides <optional: cropped at the base of the neck so the face is only learned from the portrait>.
RIGHT PANEL: close-up side profile at exactly 90 degrees, ear visible.

FACE AND HAIR: exactly as in @selfie, every mole, freckle and small asymmetry in place.

OUTFIT: <plain, specific garments - neutral clothes make the sheet reusable across films>. No jewellery, no props.

LOOK: ultra-realistic studio photograph - visible skin pores, individual hair strands with flyaways, real fabric with natural folds. Soft even studio light. No text, no labels, no logos.
```

Use a selfie looking straight at the camera in even light. State age, height and build when they matter: without them the same person can come out 15 in one sheet and 35 in the next.

### Age variant from the same selfie

Add two blocks:

```
IDENTITY: clearly the same person as in @selfie, <many years younger / older>. Keep from the photo: gender, ethnicity, eye shape and colour, eyebrow shape, nose, lips, ears, skin tone, natural hair colour and texture, every mole and freckle in its exact place.

AGE CHANGE: natural proportions of a <6>-year-old - <rounder face, fuller cheeks, softer jaw, smaller nose, larger eyes relative to face, thin neck, narrow shoulders, a missing front tooth>; <a simple age-true haircut>.
```

Lens for portraits of children: 65 mm reads natural and flattering.

---

## 4. Multi-shot video scene

```
FORMAT: <one sequence of N shots joined by hard cuts | one continuous shot>, <length> s. <Camera approach for every shot, e.g. HANDHELD on an ARRI Alexa 35 resting on the operator's shoulder, 50 mm anamorphic - a heavy camera carried by a living person>.

CAST: exactly <N> figures exist in this video - <tag 1>, <short visual ID>, 100% matches the reference; <tag 2>, ... Each appears <where>. <Everything else is empty / crowded with ...>.

LOCATION: <tag> supplies the geography, materials and light - <recap of the plate in one sentence so the model knows what matters>.
  or
LOCATIONS: <NAME>: <full text description> (one per place, for places without a plate)

SHOT 1 (0-5 s). <SIZE: WIDE / MEDIUM TWO-SHOT / CLOSE-UP>, <HANDHELD/LOCKED>, <lens>, <where the operator is and how far from the subject>, <camera height>, <how the camera moves and how it feels>. <Action, beat by beat, with physical detail>. <Any dialogue in quotes, with the voice described>.

SHOT 2 (5-10 s). ...

SHOT N (... s). ... <The last frame: exactly what is in it, because the next scene cuts from it>.

ACTING: <per character: the emotion and where it lives physically - eyes, head tilt, hands, breathing>.

CAMERA: <the operator's behaviour in every shot>: unstabilised, 24 fps, 180-degree shutter; the frame breathes; small horizon rolls that right themselves; reframes half a beat late; moves start a touch late, overshoot and settle.

LENS: <one lens for every shot, or per shot>; <bokeh shape, flares, edge softness, where focus holds>.

LIGHT: <motivated sources per location>.

AUDIO: the track contains exactly this and only this: <every sound in order, and the lines of dialogue>. <No music. | Music only in shot N, from a source in the scene.>

STYLE: realistic cinematic film, <aspect>, <film look>, <palette>.

LOCKS: <counts - exactly N people / one tree / one dog>; <objects that stay put>; <wardrobe that stays>; <the last frame is ...>.
```

Shot lengths: 2-5 s each for memories and montage; 5 s for dialogue beats. 15 s scenes take 3-6 shots.

---

## 5. One continuous shot with a reveal

For trend-style single takes (portal, run-to-dream, a stunt), add timed beats and CRITICAL blocks for the 2-4 things the take dies without:

```
<Model / format line>: one continuous <N>-second shot.

CHARACTER REFERENCE: face - @selfie (face ONLY: ignore clothes, hair styling, pose, light); everything else - @character_sheet. Outfit: <...>.

CRITICAL - <ANATOMY / FACE VISIBILITY / DIRECTION / SOUND / LIGHT / REALISM>. NON-NEGOTIABLE: <the rule in physical terms>.

0-3 s: <beat>
3-6 s: <beat>
...

CAMERA SETUP: <who is filming and with what - "a friend films her from a few steps away on an iPhone, handheld micro-shake, auto-exposure breathing">.

Negative prompt: <the specific failure modes for this shot - wrong face, camera zooming while she runs, castle visible before the turn, golden-hour light, music>.
```

Reveal rules:
- Keep the payoff **out of frame** until one motivated camera move (a lift, a pan the operator would really make).
- **One direction**: where the subject looks = where they move = where the camera reveals.
- Phone-filmed realism beats "cinematic" for anything that should feel like it really happened.

---

## Vocabulary that reliably changes the result

**Camera bodies**: ARRI Alexa 35 (warm cinematic), RED Monstro 8K (crisp action), iPhone 15 Pro handheld (documentary truth, trends).
**Lenses**: 32 mm (inside cars, tight rooms), 35 mm spherical (stills, natural), 50 mm anamorphic (intimate, oval bokeh, horizontal flares), 65 mm (portraits, character sheets), wide 84° (ride-along chaos).
**Operator language**: "operator walking backward six metres ahead", "braced low against the windscreen", "crouching at the foot of the tree looking steeply up", "riding in the car ahead facing back".
**Handheld truth**: frame breathes with the operator's breath, footsteps read as soft bobs, horizon rolls 1-2° and rights itself, reframes half a beat late, focus breathing on the eyes.
**Light**: name the real source ("sun through the bay window in stripes through the blinds", "tree lights and the fireplace as key from below"), the fill ("warm bounce off the carpet") and the falloff ("the far side of every face in soft warm shadow").
**Era looks**: "warm early-2000s 35 mm film, soft halation, visible grain" for memories; "cool blue dusk, no orange or golden tones" to avoid the default AI sunset.
**Anti-float**: "no stabiliser smoothness, no drone glide, no slow push-in unless stated" - AI video defaults to a floating zoom; human camera language replaces it.
