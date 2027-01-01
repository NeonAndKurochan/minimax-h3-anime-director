# MiniMax H3 local prompt adapter

Source: MiniMax's [model card](https://huggingface.co/MiniMaxAI/MiniMax-H3), [base guide](https://github.com/MiniMax-AI/MiniMax-H3/blob/main/skills/h3-prompt-writing/references/base-en.txt) and [reference guide](https://github.com/MiniMax-AI/MiniMax-H3/blob/main/skills/h3-prompt-writing/references/ref-en.txt), checked 2026-12-27 JST. Consult the actual installed inference workflow for available resolutions, mode, duration and frame count. H3 Base supports 4–15 seconds and normally 768p short side; lower preview settings depend on local implementation. Context-IR and 2K regeneration are separate hosted stages, not part of the released local Base. This skill writes the structured prompt locally without calling them.

## Mode and prompt
- T2VA: no reference frame.
- I2VA: exact first image; connect its visible composition to motion.
- FL2VA: two exact endpoint images; connect the states physically, normally one continuous take unless specified.
- L2VA: final frame only; check that the installed local mode supports it.
- Ref2VA: reusable image/clip/audio references rather than automatically treating any image as frame 0. Up to 9 images, 3 video clips, 3 audio clips, total 12 files; AV references each 2–15s, total of each AV type ≤15s. Audio-only availability depends on implementation; require an image/video alongside audio.

Base modes use the official ordered fields:
integrated_multimodal_description, overall_soundscape, non_diegetic_music.
Before these, use the appropriate official alignment instruction for I2VA/FL2VA/L2VA. Set start 0.00, end to effective output duration to two decimal places, and final shot index to the real final shot. The exact alignment templates are in the linked official base guide. T2VA needs no alignment line. Start the body with [Shot 1], then later cuts as [Shot N] At MM:SS.mmm. Times are local to that clip, strictly increasing and before the end. No artificial cut between actions within one take.

Ref2VA uses six ordered fields: subject_definitions, summary, retention_analysis, detailed_description, overall_soundscape, non_diegetic_music. Assign stable <Subject N>, <Picture N>, <Video N>, <Audio N> according to their roles and actual bound assets. Do not invent bindings. Match the official task-type prefix, retention markers and label usage from the ref guide. Describe actual shot appearance/action rather than reference relationships alone. Include a style opening before [Shot 1] in detailed_description.

For speech, use stable (S1), (S2) IDs, literal words inside <d>[Japanese] …</d> (or actual language). Keep spoken text exactly as supplied. Stage who is speaking, mouth opens only for the spoken period; non-speakers and off-screen voiceover subjects keep lips closed. Use official cut-continuity notation if a line crosses a shot boundary. Specify quiet portions and observable mouth behavior. Use N/A for non_diegetic_music if absent, and for overall_soundscape only for complete silence.

## Local-first experiments
Keep resolution/seed/duration/mode fixed when comparing prompt changes. Start with the most uncertain visual beat, test only allowed assets, save outcome and version. No external API call, resource installation, or configuration change by this skill. If local H3 is not running or has insufficient VRAM, provide prompts/manifest and report blocker; don't silently substitute a paid path.

## Offline syntax card
Use these protocol strings with actual final shot index and decimal duration substituted; bracketed variables are not literal output.
- I2VA: For the target video, at 0.00 seconds into the target video, <Picture 1> (from [Shot 1]) is fully referenced.
- FL2VA: How the reference pictures align with the target video — Picture 1 (from Shot 1) aligns with the 0.00-second mark of the target video; Picture 2 (from Shot N) aligns with the S.SS-second mark of the target video.
- L2VA: How the reference pictures align with the target video — <Picture 1> (from [Shot N]) aligns with the S.SS-second mark of the target video.
Ref2VA task types: reference generation; keyframe completion; video editing; video continuation; audio reuse; audio reference. Combine applicable types in one bracketed prefix, joining with +. Visible retention markers: fully_preserved, partially_preserved, attribute_transfer, weak_reference. Audio markers: fully_copy, partially_copy, reference, weak_reference. Define each tracked role once, including source and relevant characteristics; use exactly those labels and actual input indices later. Use these facts with the user's actual local node mapping. For unusual cases consult official documentation before output, not a paid API.
