# {{CHARACTER NAME}} — Master Character Style Guide

> **Template status: LOCKED (2026-12-21).** This file is the master format
> for every RAMJETT BUZZ MARINES character guide. Change its structure or
> Series Constants only in a dedicated commit that updates every existing
> guide to match.

<!--
HOW TO USE THIS TEMPLATE
1. Copy the whole `characters/_TEMPLATE/` folder to `characters/<kebab-case-name>/`.
2. Add the character's reference sheet image as `reference-sheet.<ext>`
   (turnaround + expression set + pose set + costume close-ups).
3. Replace every {{PLACEHOLDER}}. Delete any "Example" lines.
4. Keep every section heading, in this order. If a section truly does not
   apply (e.g. no costume for a creature), keep the heading and write "N/A —"
   with the reason, so every guide in the series reads the same way.
5. Flip Status to LOCKED only once the reference sheet is approved.
6. Add the character to the list in `characters/README.md`.
Delete this comment block when done.

Section structure is modelled on the first locked guide,
`characters/dimitri-pouletov/STYLE_GUIDE.md`. Use it as a worked example.
-->

**Status: {{DRAFT | LOCKED}}** — this document and `reference-sheet.{{ext}}`
are the canonical, version-controlled source of truth for this character.
Every video, image, or animation shot that includes {{CHARACTER NAME}} must
conform to the specs below. Do not regenerate or re-interpret the design from
scratch; always generate *from* this sheet (image reference + prompt text
together).

## Reference Asset
- `reference-sheet.{{ext}}` — full turnaround/expression/pose sheet. Treat
  this as the single master reference image. Feed it (or crops of it) into
  every image/video generation call as a style/character reference, not just
  as descriptive text.
- Pitch-bible source(s): {{page refs, e.g. "Pitch Bible p.4 (The Apprentice card), p.6 (Pilot Arc)"}}

## Series Constants (do not edit per character)
These apply to every RAMJETT BUZZ MARINES character and override anything in
an individual guide that contradicts them.

- **Franchise DNA:** Blue-collar grit + high-stakes action + earned
  mentorship. "Raw firepower holds the line, but engineering ingenuity wins
  the war."
- **World:** deep-space ice-mining frontier (Sector 7 rigs, the Ramjet Buzz
  Marines academy, hangars full of drilling rigs and dropships). Survival
  comes from "quick thinking, a heavy wrench, and a perfectly calibrated
  plasma cutter," not capes.
- **Tone split:** *the Glamour* (the aspirational academy ideal) vs. *the
  Reality* (grease-stained rig work). Show both sides; default to the
  Reality for in-story shots.
- **Approved visual directions** (pick one per deliverable, log it in
  "Render Style" below; never mix two in a single shot):
  - **A — Neon Synth:** retrowave, high-contrast, stylized framing. Title
    sequences.
  - **B — Dynamic Action:** aggressive vector styling, speed lines,
    comic-book energy. Key art.
  - **C — Classic Defender:** Saturday-morning cartoon, bold primary colors.
    Youth-demographic / merch.
  - **In-story (comic + pilot):** cel-shaded anime/manga line art, cool
    steel-blue environments, navy academy uniforms (as on Pitch Bible pp.3–8).
    This is the official character look for the cast (decided 2026-12-27).
    Pixar-style renders of the Rookie/Veteran in the decks are reference
    only, never a character reference image.
- **Energy accents:** void blacks contrasted with magenta and yellow energy
  bursts. In hero/action shots the glowing chest emblem is a central light
  source.
- **Silhouettes:** strong, confident, dynamic posing that implies constant
  forward momentum.

## Identity
| Field | Value |
|---|---|
| Name | {{Full name / callsign}} |
| Role | {{e.g. Apprentice engineer, Veteran commander, Threat}} |
| Archetype | {{e.g. The Rookie / Engineer, The Veteran / Defender}} |
| Approx. age | {{age}} |
| Height | {{height}} |
| Build | {{build}} |
| Personality | {{2–4 words}} |
| Primary skillset | {{e.g. Engineering / Tech Improvisation}} |
| Weapon / tool of choice | {{e.g. Plasma Cutter & Heavy Wrench}} |
| Approach to threat | {{e.g. Improvised Defense Grids}} |
| Narrative role | {{one line}} |
| Arc | {{one line, what they learn}} |

## Distinguishing Traits
- {{trait}}
- {{trait}}
- {{trait}}

## Signature Colour Palette
List every colour allowed on the character, primary first. Name the single
accent colour that should "punch through" in every shot.
- {{Primary — e.g. Navy blue (uniform)}}
- {{Secondary}}
- {{Neutral}}
- {{Accent — the one warm/saturated note}}

Materials: {{fabric, armor, finish — e.g. matte gunmetal plate armor, padded
flight-suit fabric}}.

## Face & Identity Details
- {{Hair: colour, cut, silhouette}}
- {{Eyes / skin / distinctive marks (scars, stubble, etc.)}}
- {{Always-on headgear or accessory, if any}}
- Keep front-face and profile proportions consistent with the "FACE &
  IDENTITY DETAILS" panel of the reference sheet: {{list the 2–3 shapes a
  generator is most likely to drift, e.g. hair silhouette, jaw width}} must
  match across every shot.

## Full-Body Turnaround (canonical poses)
Four fixed camera angles — use these as the base silhouette for any new angle:
1. Front view
2. 3/4 view
3. Side profile
4. Back view

Base outfit in all four: {{head-to-toe list of the default costume}}.

## Expression Sheet (locked set of {{N}})
Use these exact labels/poses as the only sanctioned expression states unless
a new one is explicitly approved and added back into this guide.
Default set (keep these 8 labels so expressions line up across characters,
then add character-specific ones at the end):
`Neutral, Happy, Angry, Sad, Surprised, Worried, Confident, Determined{{, extra}}`

## Pose & Body-Language Sheet (locked set of {{N}})
Default set (same reasoning — keep the 6 shared labels, append extras):
`Neutral standing, Walking, Sitting, Relaxed, Tense, Action-ready{{, extra}}`

Backdrop convention: {{default environment for this character's sheet and
shots — e.g. rig engineering bay, academy hangar}}.
Lighting: {{key, temperature, which colour is the only warm/saturated note}}.

## Costume Construction Details (for close-ups / texture consistency)
- Neckline: {{}}
- Sleeves / cuffs: {{}}
- Waist / belt: {{}}
- Fabric / finish: {{}}
- Back detail: {{}}
- Insignia / emblem: {{placement, colour, whether it glows}}
- Accessories / props: {{}}

## Render Style
| Use | Direction | Notes |
|---|---|---|
| In-story (comic / pilot) | {{In-story anime/manga}} | {{}} |
| Key art | {{A / B / C}} | {{}} |
| Merch / badging | {{A / B / C}} | {{}} |

## Usage Rules for Video Generation
1. **Always attach `reference-sheet.{{ext}}`** (or the relevant panel crop)
   as an image reference alongside the text prompt — do not rely on text
   alone.
2. **Pose/expression must be drawn from the locked lists above.** If a shot
   needs something outside those lists, design it as an extension here first
   (see "Extending This Guide"), don't improvise it only in a video prompt.
3. **Palette is fixed**: {{list}} only. No other accent colours unless
   explicitly approved and logged in this file.
4. **Proportions are fixed**: {{height/build}}, {{key silhouette shapes}} as
   shown in the Face & Identity panel. Don't let a generator drift head size,
   hair/headgear shape, or costume silhouette between shots.
5. **Continuity across shots/scenes**: when generating a new shot, reference
   the *closest matching* pose/expression tile from this sheet rather than
   generating freeform, to keep the character visually identical scene to
   scene.
6. **One render style per shot**: use the direction logged in "Render Style"
   for the deliverable; never blend two directions.
{{7. Character-specific rule, if any}}

## Redo / Shot Prompts
Shot-specific prompts live in `redo-prompts/<shot-name>.md`, one file per
shot. Use `redo-prompts/_SHOT_PROMPT_TEMPLATE.md` as the starting point.

## Extending This Guide
New poses, expressions, outfits, or props for {{CHARACTER NAME}} should be
added as new rows/sections in this file (with a generated sample added to
`characters/{{folder-name}}/`) rather than created ad hoc in a single video
prompt — that keeps this guide the single master template going forward.

## Change Log
| Date | Change | Approved by |
|---|---|---|
| {{YYYY-MM-DD}} | Initial guide created from template | {{name}} |
