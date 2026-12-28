# Fixing takes and planning the edit

## First decide: fix in the edit, or regenerate?

Regenerating is the expensive habit. Before rewriting a prompt, check whether the shot already exists somewhere in the takes:

- Acting is great but the face drifts? If the face is small, turned away or behind hair in that shot, it doesn't matter: use it.
- One model nailed the face, another the camera? Cut between them shot by shot.
- No clean match cut generated? Reuse the last seconds of scene 1 as the return at the end.

Regenerate only when the story beat itself is missing or broken in every take.

## Common failures and fixes

| What went wrong | Likely cause | Fix in the prompt |
|---|---|---|
| Metal or masked face laughing looks uncanny | Big expressions on rigid faces | Ask for a calm smile, emotion in the eyes, head tilt and body; keep laughter in the sound, not the face |
| The person's face changes between shots | Weak identity lock, model choice | Tag the selfie as face-only, list the features to keep, use Seedance-class model for face shots; hide the face in shots from the looser model |
| Age looks wrong (kid looks 15, adult looks 35) | Age not stated | State the exact age in every sheet and every shot, with the proportions that mark it |
| Camera floats, slow AI zoom | Default model motion | Name the operator, the rig and how the frame moves; "unstabilised, no slow push-in" |
| Shot feels static and robotic | Locked framing, no operator | Give the operator a position and a reason to move; add breathing, late reframes |
| Extra people or objects appear | No count lock | LOCKS: "exactly two figures", "one tree, one dog, only in shot 3" |
| Reveal is visible too early | Camera direction not controlled | Payoff off-frame until one named camera move; negative prompt "X visible before the turn" |
| Character runs one way, camera reveals the other | Directions not tied | Look direction = run direction = reveal direction, stated once in plain words |
| Generic music on the track | No AUDIO block | "The track contains exactly this and only this: ..."; music only where a source plays it |
| Golden-hour orange everything | Model default | Name the light ("cool blue dusk, no orange or golden tones") |
| Backpack on the front, odd costume errors | Wardrobe described loosely | Say how and where it's worn ("worn on both shoulders, on its back"); describe outfit in every panel |
| Body too big, legs too short | Proportions unstated | Give height and a proportion rule ("legs more than half the body height") |
| Memories feel like a plot, not memories | Shots connected by logic | Make them short, random, specific single moments with one physical gag each |
| Montage too thin | Too few beats | Add shots; 2-3 s each; spread across ages or seasons |

When rewriting, show the user a numbered list of the changes first, then the complete new prompt. The list is what they learn from; the prompt is what they paste.

## Edit plan

Write it as a table:

| # | Shot | Source take | In-out (s) | Note |
|---|---|---|---|---|

- Order: hook first, always. If the strongest image is late, open on a 1-second flash of it.
- **Match cut**: cut on matching framing (centred face to centred face), matching motion, or matching shape. Trim 3-6 frames either side until it feels invisible.
- **The beat**: land the main reveal cut on a downbeat of the track.
- **Every shot earns its place**: if it's only there because it's pretty, cut it.
- **Music**: choose the track before generating when possible; emotional story pieces suit instrumental, melodramatic music; trends suit the trending audio. Diegetic music (a car stereo) can live inside one shot.
- **SFX**: if generated sound feels fake, mute it and lay real SFX in the edit; layer heavier SFX on key hits (an impact, a door).
- **Grade**: unify takes from different models with one grade (DaVinci Resolve or Premiere Lumetri); different models drift in colour.

Hand-offs: `cinematic-score-design` (score and sound design), `sound-effects` / `openverse-sfx` (SFX), `reel-export` (platform exports), `remotion-best-practices` or an ffmpeg pipeline for programmatic assembly.
