# Illustrative 10-second scene patterns

These are fresh examples inspired by the direction tests, not their verbatim prompts or guaranteed render results. Use the actual first frame and effective duration to formulate each complete prompt.

| Scene | Key visual event | Camera | Audio |
|---|---|---|---|
| Friendly fantasy sword sparring | Approach, one readable clash, recoil and return to ready stance | Medium-wide follows both; brief closer view only if contact remains visible | Footsteps, metal contact, brief battle cries if asked |
| Fictional flight exhibition | Acceleration, bank around a floating marker, descent and rising turn | Track from rear three-quarter, arc to side, widen for climb | Wind and fictional propulsion |
| Letter reveal | Open, read, surprise, tearful smile | Hands into face, no gratuitous cuts | Paper rustle, breath |
| Two-person conversation | First person speaks, second replies, first reacts | Stable two-shot and motivated reaction framing | Literal supplied dialogue, distinct speaker IDs |
| Rainy city walk | Passing warm light illuminates face beneath umbrella | Smooth side tracking, gradual reveal | Soft rain and footsteps |
| Evening cafe | Adult lifts cup, places it back, turns and smiles | Slow eye-level dolly | Room tone and cup contact |
| Stage acrobatics | Professional adult dancer performs a spin and controlled landing | Full-body framing shows grip and balance | Stage ambience, no score unless requested |

## I2VA example: fantasy practice duel

Assumption: an authorized first frame depicts two adult fantasy performers facing each other with practice swords in a courtyard, 10.00 seconds effective duration. Check and adapt to the real frame.

```text
For the target video, at 0.00 seconds into the target video, <Picture 1> (from [Shot 1]) is fully referenced.

integrated_multimodal_description:
[Shot 1] A clean, hand-drawn 2D anime scene. Preserve the two performers' faces, outfits, practice swords and courtyard geometry from the first frame. Both step forward and exchange a quick, readable series of practice strikes. At the decisive clash their blades visibly meet at the center of the frame; a brief stylized spark appears at that point, and both recoil before resuming their ready stances. The camera tracks from a medium-wide three-quarter angle, keeps both performers and the blade contact visible, and settles at the end. No cut.

overall_soundscape:
Courtyard ambience, quick footsteps, crisp practice-sword contact synchronized to visible clashes.

non_diegetic_music:
N/A
```

For a motion-reference transfer, explicitly state the reference video supplies movement only and the authorized character image supplies appearance. Neither role guarantees perfect disentanglement; verify the output. For spoken dialogue follow the official H3 speaker/tag format in the H3 guide.
