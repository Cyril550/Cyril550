# Characters

Locked master style references for recurring video characters. Each
character gets its own folder containing:

- A reference sheet image (full turnaround, expression set, pose set,
  costume detail close-ups) — the canonical visual source of truth.
- A `STYLE_GUIDE.md` transcribing identity, proportions, palette, locked
  pose/expression sets, and usage rules for generation.
- Optional `redo-prompts/` with one prompt file per shot.

Once a character folder is added here, treat it as locked: new shots should
be generated *from* the reference sheet and guide rather than redesigned
from scratch, and any approved additions (new poses, expressions, outfits)
get appended back into that character's `STYLE_GUIDE.md`.

## Master template

[`_TEMPLATE/STYLE_GUIDE.md`](./_TEMPLATE/STYLE_GUIDE.md) is the **LOCKED** (2026-12-21) master
format for every character guide. It follows the section structure of the
first locked guide ([Dimitri Pouletov](./dimitri-pouletov/STYLE_GUIDE.md)),
adds the RAMJETT BUZZ MARINES series constants from the pitch bible, and adds
a Render Style table and Change Log.

### Adding a new character

1. **Copy the template folder.**
   ```sh
   cp -r characters/_TEMPLATE characters/<kebab-case-name>
   ```
2. **Add the reference sheet** as `characters/<name>/reference-sheet.<ext>`.
   It should show the four-angle turnaround, the expression set, the pose
   set, and costume close-ups, like Dimitri's sheet.
3. **Fill in `STYLE_GUIDE.md`.** Replace every `{{PLACEHOLDER}}`. Pull
   identity, skillset, weapon, narrative role and arc from the pitch bible
   (see the roster below for what it already gives you).
4. **Keep the structure.** Don't rename, reorder or drop section headings. If
   a section doesn't apply, write `N/A —` and the reason.
5. **Don't edit "Series Constants"** inside a character guide. If a
   series-wide rule changes, change it in `_TEMPLATE/STYLE_GUIDE.md` and in
   every existing guide in the same commit.
6. **Keep the shared expression and pose labels** (8 expressions, 6 poses) so
   shots can be matched across characters. Append character-specific labels
   after them.
7. **Pick a render style per deliverable** in the Render Style table, using
   the approved directions (In-story, A Neon Synth, B Dynamic Action,
   C Classic Defender).
8. **Lock it.** Set `Status: LOCKED` once the reference sheet is approved,
   add a Change Log row, and add the character to the list below.

### Writing a shot prompt

Copy `_TEMPLATE/redo-prompts/_SHOT_PROMPT_TEMPLATE.md` to
`characters/<name>/redo-prompts/<shot-name>.md`. Always pick a pose and an
expression from the locked lists and attach the reference sheet to the
generation call. See
[`dimitri-pouletov/redo-prompts/action-corridor-run.md`](./dimitri-pouletov/redo-prompts/action-corridor-run.md)
for a worked example.

### Updating an existing character

Add the new pose, expression, outfit or prop as a row in that character's
guide, put a generated sample in its folder, and log it in the Change Log.
Never introduce it only inside a shot prompt.

## Characters

- [`dimitri-pouletov/`](./dimitri-pouletov/STYLE_GUIDE.md) — Dimitri
  Pouletov, Russian Superspy Rooster (LOCKED)

## Roster from the pitch bible (not yet locked)

These come from `Ramjet_Buzz_Marines_Pitch_Bible.pdf` and
`Ramjet_Buzz_Marines_PitchFF.pdf`. Each needs a reference sheet before it can
be locked with the template.

| Character | Archetype | Skillset | Weapon / tool | Narrative role / arc | Visual notes from the bible |
|---|---|---|---|---|---|
| Kaito | The Apprentice (Rookie / Engineer) | Engineering / tech improvisation, defense-grid routing | Plasma cutter & heavy wrench | Relatable proxy and quick-thinking problem solver. Learns that engineering is a vital form of combat. | Teen, dark brown hair, navy academy flight suit with silver collar ring and shoulder armor, gloves, single duffel bag on arrival |
| Commander Jax | The Veteran (Defender) | Frontline combat / unit tactics, geological scanning | Heavy pulse rifle | Aspirational mentor with the scarred reputation. Learns to trust untested recruits in live fire. | Grey-streaked undercut, stubble, heavy gunmetal plate armor with gold winged chest insignia |
| The Glacial Scourge | Threat (swarm) | Swarming, targets disabled mining drones | N/A | Antagonist force of the pilot, "The Ice Miner's Apprentice" | Jagged translucent crystalline exoskeleton, erratic speed that ignores friction, ice-blue palette |

The pitch decks also show the "RM" hero mascot in the Neon Synth, Dynamic
Action and Classic Defender directions, and an earlier Pixar-style take on
the Rookie and Veteran.

**Decision (2026-12-27, Cyril): the anime style is the official look for
Kaito and Commander Jax.** Build their reference sheets and style guides from
the anime-style art (Pitch Bible pp.3–8, PitchFF pp.2 and 4). The Pixar-style
Rookie/Veteran art (Pitch Bible p.2, PitchFF p.3) is reference only: use it
for mood or personality cues, never as a character reference image.
