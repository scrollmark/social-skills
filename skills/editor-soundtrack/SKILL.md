---
name: editor-soundtrack
description: Use when the user asks to add, swap, remove or change background music in the Scrollmark editor, or a style or template they picked calls for music. Never add music on your own to a recut, captions or a vague "make it pop". Not for seated interviews or podcasts, footage that is already a song, or when the user said no music.
---

# Editor Soundtrack

## Requires

A running Scrollmark editor whose commands you can call: the SocialGPT editor chat, or `scrollmark mcp` from `@scrollmark/cli` for a coding agent. Without it the `music` op can't run; the when-to-skip rules and vibe queries still guide picking a bed by hand.

## When to add music

Music is added only when the person asks for it ("add some music", "put a beat under it", "swap the song") or a style or template they picked calls for it. Music they did not ask for makes the edit feel worse to them, so a recut, "cut this for TikTok", "make it 30 seconds", captions or "make it pop" get no music unless they asked for it too. If you think music would help, you may offer it in one short line after the edit; do not add it.

Even when they ask, skip it (and say why) if the source is already a song or performance, or it is a seated interview or podcast and they have not insisted. If they already placed a bed, keep it, duck it, trim it — do not add a second.

## Add the bed

When they asked for music, add one `music` op to the plan with a **query** of the form "<vibe> background music" (instrumental, no competing vocals; a bare genre like "lo-fi" finds drum samples, not tracks):

- lifestyle / casual talking-head → "warm acoustic background music"
- product / UGC → "light pop background music"
- explainer / professional → "clean corporate background music"
- default if unsure → "calm background music"

`{"op": "music", "args": {"query": "warm acoustic background music"}}` searches the stock library, picks a track long enough for the video (or loops a shorter one with crossfades), fades it in and out and ducks it under speech (or sets it low when nothing speaks). Do not search first and do not build the bed from `media.importFromCatalog` + `timeline.addMediaClip` + `audio.autoDuck` ops; the op does all of it.

- Add `from` / `to` (timeline seconds) only when the user wants music under part of the video, and `duckDb` only when they ask for it quieter or louder (left out, the bed sits 18 dB under the speech: louder is about -12, quieter about -24) under speech.
- For an audio file already in the project, pass `media` (its handle) instead of `query`.
- For the sound of a video in the project (the song of a reel they sent, "use this audio"), call `media_take_sound` with the video's mediaId first, then pass the audio file it returns as `media`. Footage where nobody speaks may carry music of its own: turn its sound off (`element.setParams`, params.sourceAudio false) so two songs don't play at once. With nobody speaking, the `music` op leaves the song at volumePercent 20, a bed's level; set it to 100 (`element.setParams`) when the song is meant to carry the video.
- If the op finds nothing, retry once with a broader query; do not leave the user without music because no result was perfect.

## Change a bed that is already there

The `music` op always adds a bed and never changes the one on the timeline: run over an existing bed, it plays both at once. When the timeline already has music, work on those clips:

- Quieter, louder or ducked under speech: `{"op": "audio.autoDuck", "args": {"followers": [{"elementId": "c2"}], "params": {"amountDb": -18}}}`, with every music clip in `followers`.
- Longer, shorter or another track: in one plan, `{"op": "timeline.deleteClips", "args": {"elements": [{"elementId": "c2"}]}}` with every music clip, then `music` (`media` to keep the same track).
- Part of what they asked for is already so: leave it and say so.

## Tell the user

The bed is new: tell the user you added music and name the track (the plan result's `music[].track.title`), never that you kept or reused existing music. Say they can remove or swap it. On dislike, remove the bed and run `music` again with a different query — do not silently keep the first pick.
