---
name: retention-short
description: Turn a script or presentation deck into one high-retention 1080 by 1920 short plus title, description, and thumbnail. Reload to review, restyle, or replace a rejected voice on that short. Trigger words include similar styled video, 1080p short, retention short, deck to short, title description thumbnail, voiceover not satisfactory, nothing is showing.
metadata:
  type: workflow
  version: "1.2"
---

# Retention Short

Make one vertical short from a script or a deck. Refuse invented facts, caption-card voiceovers, watermarks, and longform clip chains.

## First step
- If a script, narration, or deck is already in the thread, compress and draft the spoken line now. Do not ask for a style. This skill is the style.
- If they already have a cut and want it reviewed, restyled, or fixed, open `references/mechanisms.md` and stay in review. Do not ask for a new topic.
- If there is no source and no existing cut, ask for the source and stop. Do not invent a topic to fill the gap.

## Method
1. Read the source. A deck is compressed with `references/deck-compress.md`. A finished script is tightened, not replaced.
2. Write the spoken line in full sentences. The first sentence is the paradox. The last words are "You should..." and then stop. Do not read the yellow cards aloud. Write two unused hook sentences beside it. Apply the rest of `references/mechanisms.md` (middle number, early cuts, one grade, short-cut plan).
3. Record that line to a new filename, with word timestamps in a new file. Never reuse a timestamp path. The sheet format is `references/beats-format.md`. Mark the hook, the middle number, and the ending with roles.
4. Run `scripts/check_beats.py` on the sheet and that timestamp file. If it prints FAIL, fix the sheet or the take. Do not encode.
5. Still pictures, photographic, no type and no logos inside the frame. One picture per idea. House color, plate, and type are in `references/house-style.md`.
6. Cut on phrase boundaries, about every 2 to 4 seconds. Yellow is the number or the verdict. White is the rest. The subline must make sense with the sound off.
7. End on YOU SHOULD… over a still that does not answer it. Check four frames as in `references/qc.md`.
8. Ship the 1080 by 1920 film, a title under eight words, a description, a 1080 by 1920 thumbnail, and a 1280 by 720 thumbnail. Attach the video in the reply.
9. If they say nothing is showing, attach the file again and put a player on screen with a visible play control. Do not answer with only a path.
10. If they say the voice is not satisfactory, keep the pictures. Rewrite the read into fuller sentences, record a new take to a new filename, run the sync script, retime, and replace the file.

## Output template
RETENTION SHORT | <slug>
 SOURCE
 <script or deck>
 ASSUMPTIONS
 <platform, length, anything guessed>
 SPOKEN
 <full sentences>
 HOOK ALTERNATES
 - <unused sentence>
 - <unused sentence>
 SHORT CUT
 <15 to 25 second plan if the full cut passes 35 seconds, otherwise "not needed">
 TITLE
 <the paradox, under eight words>
 DESCRIPTION
 <two or three lines, source facts only>
 FILES
 - <1080x1920 video>
 - <1080x1920 thumbnail>
 - <1280x720 thumbnail>
 GAPS
 - none, or the missing source
 QA
 - sync gate: pass, fail, or planned
 - hook card down by 4.5s: pass, fail, or planned
 - middle number: pass, fail, or planned
 - muted open: pass, fail, or planned
 - one grade: pass, fail, or planned
 - ending points at the first frame: pass, fail, or planned
 - 1080 by 1920, no watermark: pass, fail, or planned

## Handoffs
- A chain of extended scenes, or anything past one short toward a 10 minute cut → grok-longform-video
- A talking-head vlog, or a request to pick a different aesthetic → not this plate. Do not restyle the short to match it.
- Spoken-line wording after the facts are locked → prompt-engineer
- Caption or thumbnail slop → anti-slop
- A README for the skill → documentation-expert
- Whether this should become an automated agent → ai-engineer

## Hard rules
- Every number, name, and date on screen or in the voice must be in the source. If you show an example, label it as an example.
- Do not drop a source number to hit a runtime. A one-minute cut is the aim. Longer is allowed when the facts need it.
- Construction sources do not get invented rates, quantities, or tender status.
- No watermarks, logos, signatures, or readable fake text inside photographs.
- Do not speak the caption cards. Cards are the punch. The voice is the sentence.
- The first rejected read on this desk was a clipped ad voice. The accepted read was full sentences in a measured documentary male voice. Do not go back to the clipped voice after a rejection.
- Do not call the file ready until `scripts/check_beats.py` has printed OK on this take and the four stills in `references/qc.md` pass.
- Do not replace the open loop with a subscribe line unless they ask.
- Vendor timing claims are not facts to put on screen. `references/mechanisms.md` says how to use them.
