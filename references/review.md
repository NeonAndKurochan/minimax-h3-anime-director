# Local rehearsal and comparison

Check which H3 modes and settings the installed inference workflow exposes. A model card is not proof a wrapper supports every feature. Separate requested duration from effective frame count and frame rate. A short risk test can reduce wasted compute, but only when the user approves a separate test; do not silently shorten approved output.

Record exact model revision, mode, source references, prompt version, seed, steps, sampler, resolution, duration/frame rate, runtime and observed result. In an A/B model comparison change only the model; in a prompt comparison keep the model fixed. Treat warm/cold cache differences as a limitation of runtime comparison.

Inspect start, key events, and end; play audio when available. Mark pass/fail/unverified for identity, target action and timing, camera, continuity, dialogue/sound, and defects (distortion, flicker, unexpected cuts). Still frames cannot verify motion quality or exact spoken words. Do not equate success of a render with proof of improvement over an untested baseline. Report the actual observations rather than numerical quality claims. For a failed local job, stop repeated submissions until the cause is understood; never fall back to a paid service unasked. Preserve versioned outputs.
