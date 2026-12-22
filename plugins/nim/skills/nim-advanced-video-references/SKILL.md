---
name: nim-advanced-video-references
description: >-
  Use before model selection for every new Nim video that uses an input audio
  or video reference, including "make a video to this track", "animate this
  portrait to my recording" and "match the motion in this clip". Select a
  compatible HappyWan or Seedance Advanced Mode variant for all inputs.
  For text or images alone, including requests for generated sound, use
  nim-generate as usual. Excludes editing a source video in place.
---

# Nim video generation with audio or video references

Use this in place of the model selection step in `nim-generate`. Keep its
version check, upload safeguards, confirmation and result handling.

Count each reference clip once as video, even if it has sound. Count separate
audio inputs independently. Ask for any missing reference the user wants to
supply. A request to generate a soundtrack, `generateAudio` and
`capabilities.hasSound` concern output sound only. If there is no input audio
or video reference, keep the usual model selection.

## Choose a compatible variant

1. Start with `models_explore` using `action: "recommend"`, `type: "video"`,
   the user's intent as `query`, and `input: "image"` (the catalog filter for
   reference media, including audio alone). Pass the actual positive counts
   below, omitting absent types. Include `minDurationMs`, `aspectRatio` and
   `resolution` when requested. Never reduce a count to fit a limit.

   | Reference | Discovery count | `generate_video` URL array |
   | --- | --- | --- |
   | Audio | `referenceAudioCount` | `referenceAudios` |
   | Video | `referenceVideoCount` | `referenceVideos` |
   | Image | `referenceImageCount` | `fileInputs` |

2. Use the live catalog name and description to identify Advanced Mode.
   Both families can report the same `generationMode.kind`. Require
   `capabilities.matchesConstraints` and check `unsupported` for conflicts.

   - **Audio without images or video** — choose HappyWan Advanced only.
     Seedance Advanced requires at least one image or video with input audio.
   - **Any video reference, or audio with images** — choose a compatible
     Seedance Advanced or HappyWan Advanced variant for the entire set.

   If recommendations contain no eligible variant, use `models_explore`
   with `action: "search"` for the eligible Advanced family or families,
   keeping the same counts and constraints. Recommendations can omit
   compatible models. Respect explicit model choices and apply defaults
   only among compatible variants.

3. Call `models_explore` with `action: "get"` for the selected catalog
   `model_id`, retaining the counts and constraints. Never hardcode an ID.
   Check `matchesConstraints` and read the live `generationContract`. Verify
   required, optional and forbidden fields, media types, item limits and
   combination rules in field descriptions. If the contract rules out the
   combination, check another eligible candidate with `get` before proceeding.

If no contract fits, the connector rejects the real counts, or an explicit
choice conflicts with the references, stop. Explain the constraint and ask
what the user wants to change. Never drop a reference, invent a visual input
or substitute generated sound.

## Generate

Use `media_upload` for each reference that needs a Nim URL. For WAV files,
set the multipart file type explicitly in the returned curl command, e.g.
`-F 'file=@beat.wav;type=audio/wav'`. Some curl versions infer a MIME type
that Nim rejects. If any upload fails, stop before generation.

Follow `nim-defaults` to show settings and any credit estimate and get
confirmation before spending credits.

Call `generate_video` with the selected `model_id`, all required fields and
only contract-supported options. Include the catalog name as `model_name`
when allowed. Send every `file_url` in its matching array above, omitting
empty arrays. Omit `sourceVideo`, which switches to editing the clip.
Set `generateAudio` only for output sound when allowed.
