---
name: minimax-h3-anime-director
description: Direct anime and 2.5D audiovisual scenes for MiniMax H3. Use for H3 text-to-video, image-to-video, endpoint-frame or multimodal reference prompts, action staging, character acting, camera movement, audio and controlled local comparisons.
---

# MiniMax H3 Anime Director

A community adaptation of nuyoah's Kling 4.5 Anime Director, specialized for MiniMax H3. This skill produces direction notes and prompts, not an inference engine.

## Direct the scene

1. Identify the one visible or audible change that makes the scene work. Establish character identity, costume, held objects, environment, screen direction and the intended final state. Inspect actual reference assets if provided; never invent a binding.
2. Pick the approach: continuous action, timed cuts, performance/dialogue, sound-driven reveal, or reference transfer. If the user has specified a choice, follow it. Ask only about decisions that genuinely affect the result.
3. Apply the upstream 80/20 principle as a heuristic: describe ordinary transitions loosely, but precisely stage the indispensable event, its prerequisites and visible consequences. Do not impose a literal word ratio. Build a cause-and-effect sequence; show what the audience needs to see, when and why. See [direction](references/direction.md) for action, aerial movement, acting, atmospheric scenes and acrobatics.
4. Use [H3 prompt formats](references/h3-formats.md) to choose real input mode and deliver the correct structured prompt. For I2VA, honor the supplied start image. For Ref2VA separate identity, motion, audio and visual references. Check actual local implementation constraints and effective duration rather than imposing a hosted workflow.
5. Give the user a short shot plan, camera and sound proposal, exact reference mapping and ready-to-use prompt. When a first frame is newly created, show it and obtain approval before starting generation unless already specifically authorized. Drafting a prompt does not authorize generation, uploads, purchases or publication. Use only authorized assets. Do not install or modify models, nodes, or credentials. Never switch to a paid service without permission.
6. For actual rehearsal or controlled comparisons, use [review](references/review.md). Keep seed/settings/references fixed where supported when evaluating a model or prompt change. Mark unverified properties honestly. Use [examples](references/examples.md) for illustrative direction ideas; they are not exact benchmark prompts.

## Delivery

Use the user's language for direction notes and generally English for H3 prompt fields unless requested otherwise. Preserve dialogue and on-screen words exactly in their original language. Specify meaningful environmental and action sounds; omit non-diegetic music unless requested. If complete silence is requested, set both sound fields accordingly. Do not reconstruct protected music. Model outputs remain subject to the model license and asset rights independently of this skill's MIT license.

See [attribution](SOURCE.md) for upstream provenance and third-party scope.
