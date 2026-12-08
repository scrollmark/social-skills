---
name: editor-captions
description: Use when adding or restyling captions in the Scrollmark editor, one word at a time (the default for "Add captions" and "Cut this for TikTok" on a talking-head video) or in short three-word chunks.
---

# Editor Captions

## Requires

A running Scrollmark editor whose commands you can call: the SocialGPT editor chat, or `scrollmark mcp` from `@scrollmark/cli` for a coding agent. Without it the steps below can't run; the kit-by-vibe list is still a fair guide to choosing a caption look in any editor.

## Pick the rhythm

- **One word at a time** (default): `captions.applyRhythm` with `mode: "word"`.
- **Three-word chunks**, when the user wants chunks rather than single words: `captions.applyRhythm` with `mode: "sequential"` and `wordsPerCaption: 3`.

Never `phrase` (8-word lines), never `phrase-plus-word` (an extra word track), and never `captions_generate`: it makes sequential chunks without the rhythm you chose.

## Turned down?

When the user said they want no captions on this video ("no captions", "I'll add my own", "take them off"), add none until they ask for captions again. A later "get it ready for TikTok" or "make it pop" is not asking: do the rest of it and leave captions out.

## Already captioned?

Read the caption state first (`project_snapshot.captions`, or `captions_getState`). If captions exist:

- "Add captions" again: they are already there. Say so and ask what to change; do not rebuild them.
- A new look ("bigger", "yellow", another font or kit, "move them up"): `captions.applyPreset` with that track's `trackId` and only what changed (`size: "l"` for bigger). Never re-run the rhythm for a restyle.
- A different rhythm the user asked for (one word at a time instead of chunks): the rhythm op, which replaces the old tracks.

## Steps

After the recut, or on a timeline that already has the keep list:

1. The rhythm op above, then `captions.applyPreset` with `kitId`, `size` and `placement`: as two ops in one `timeline_applyPlan`, or as `captions_applyRhythm` and `captions_applyPreset` outside a plan.
2. Pick one `kitId` from this set. Choose from the footage (transcript, setting, what they are selling). Do not call `captions_listPresets` just to browse.

   - `handwritten` — casual talking-head, lifestyle, personal story, home or messy setting
   - `soft-promo` — product, beauty, UGC, "check this out" energy
   - `podcast-plate` — interview, seated conversation, darker or serious talk
   - `clean-minimal` — default if unsure; explainer, professional, clean talking-head

   Do not use `tiktok`, `creator-classic`, `sticker-box`, `cinematic`, `yellow-punch`, `meme-loud`, or `active-word` unless the user names that look.
3. Size: `s` for word captions, since at `m` long words clip on a vertical video; `m` or `l` only when the user asks for bigger captions.
4. Placing for a platform (the user named one, or the editor's safe zone shows one): pass the same `platform` to `captions.applyRhythm` and to `captions.applyPreset`. The preset recomputes where captions sit, so leaving it out of either call puts them back under the platform's caption block. Then check that platform with `qc_run` (`checks: ["document"]`) and fix what it finds with `qc_applyFix`.
5. If captions already exist with role `word`, `captions_resync`. It keeps their kit, colour and size, so do not apply a preset afterwards unless the user asks for a different look.
6. Check the plan result's `frames[].overlaps`. A caption track over itself (`"t1 (1 cue)"` with `"t1 (1 cue)"`) means each word was captioned twice, usually because the same speech plays twice (the footage on two tracks, a voiceover over clips with their own words). Follow the result's `text_overlap` note: `captions_planCues`, then `captions_replaceTracks` with those cues and the same `kitId`, `size` and `placement`; then `preview_inspectFrames` at those seconds.
